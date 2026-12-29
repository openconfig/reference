# gNMI DataType Filter Extension

**Contributors:** Evan Goodwin

**Date:** December 16, 2026

**Version:** 0.1.0

## 1. Purpose

The gNMI `Get` RPC natively supports filtering returned data tree elements by
type via `GetRequest.DataType` (`ALL`, `CONFIG`, `STATE`, `OPERATIONAL`), as
defined in Section 3.3.1 of the
[gNMI Specification](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md).
The `Subscribe` RPC (`STREAM`, `ONCE`, and `POLL` modes) has no equivalent
mechanism to filter returned elements by `DataType`.

When telemetry collectors subscribe to broad schema subtrees (for example,
`/interfaces`, `/components`, or `/system`), targets return all matching
configuration and operational state leaves across every nested container.
Explicitly enumerating `/state` subpaths in a `SubscriptionList` does not scale
across deeply nested OpenConfig hierarchies, breaks when new subtrees are added
to a model, and cannot be used at all on YANG models that do not segregate
`config true` and `config false` leaves into separate containers.

Meanwhile, `Subscribe` in `ONCE` mode is widely preferred over `Get` for
retrieving large subtrees because it streams incremental `Notification` messages
with explicit `sync_response` framing rather than assembling a single monolithic
`GetResponse`. The absence of `DataType` filtering on `Subscribe` leaves a
feature gap between `Subscribe` (`ONCE`) and `Get`, forcing clients that need
`STATE`-only, `OPERATIONAL`-only, or `CONFIG`-only snapshots to remain on `Get`.

While the existing
[Config Subscription Extension](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-config-subscriptions.md)
(`ConfigSubscription`) addresses `CONFIG`-only streaming with commit-boundary
synchronization (`ConfigSubscriptionSyncDone`), it does not support `STATE`-only
or `OPERATIONAL`-only subscriptions, nor general `GetRequest.DataType` parity.

This proposal introduces the **gNMI DataType Filter Extension**
(`gnmi_ext.DataTypeFilter`), allowing clients to restrict the types of data tree
elements returned in a `Subscribe` RPC. Management and monitoring systems
benefit from this extension because it:

1. Reduces target CPU, memory, and serialization load by skipping excluded
   subtrees and shrinking server-side sample-diffing caches.
2. Reduces bytes transmitted on the wire and collector ingestion volume by
   omitting unneeded configuration or state leaves.
3. Closes the feature parity gap between `Subscribe` (`ONCE`) and `Get`.

The gNMI DataType Filter Extension protobuf specification is defined in
[gnmi_ext.proto](https://github.com/openconfig/gnmi/blob/master/proto/gnmi_ext/gnmi_ext.proto).

## 2. Demo Model

To illustrate `DataType` filtering behavior, consider the following YANG model
containing read-write configuration leaves (`config true`), read-only applied
configuration state leaves (`config false` mirroring configured values), and
read-only derived operational state leaves (`config false` reflecting runtime
device state):

```yang
module example-interfaces {
  namespace "http://example.com/interfaces";
  prefix ex-if;

  container interfaces {
    list interface {
      key "name";

      leaf name {
        type leafref {
          path "../config/name";
        }
      }

      container config {
        leaf name {
          type string;
        }
        leaf enabled {
          type boolean;
        }
        leaf mtu {
          type uint16;
        }
      }

      container state {
        config false;

        leaf name {
          type string;
        }
        leaf enabled {
          type boolean;
        }
        leaf mtu {
          type uint16;
        }
        leaf oper-status {
          type enumeration {
            enum UP;
            enum DOWN;
          }
        }
        container counters {
          leaf in-octets {
            type uint64;
          }
        }
      }
    }
  }
}
```

Its tree representation:

```
module: example-interfaces
  +--rw interfaces
     +--rw interface* [name]
        +--rw name      -> ../config/name
        +--rw config
        |  +--rw name?      string
        |  +--rw enabled?   boolean
        |  +--rw mtu?       uint16
        +--ro state
           +--ro name?          string
           +--ro enabled?       boolean
           +--ro mtu?           uint16
           +--ro oper-status?   enumeration
           +--ro counters
              +--ro in-octets?   uint64
```

Suppose the target holds the following data for `Ethernet1`:

```
interfaces {
  interface Ethernet1 {
    name "Ethernet1"
    config {
      name "Ethernet1"
      enabled true
      mtu 9000
    }
    state {
      name "Ethernet1"
      enabled true
      mtu 9000
      oper-status UP
      counters {
        in-octets 1048576
      }
    }
  }
}
```

## 3. Definition

### 3.1 Protobuf Specification

The `DataTypeFilter` message is defined as a well-known extension in
`gnmi_ext.proto` at tag `7` of `gnmi_ext.Extension`:

```proto
message Extension {
  oneof ext {
    RegisteredExtension registered_ext = 1;     // A registered extension.
    // Well known extensions.
    MasterArbitration master_arbitration = 2;   // Master arbitration extension.
    History history = 3;                        // History extension.
    Commit commit = 4;                          // Commit confirmed extension.
    Depth depth = 5;                            // Depth extension.
    ConfigSubscription config_subscription = 6; // Config Subscription extension.
    DataTypeFilter data_type_filter = 7;        // DataType filter extension.
  }
}

// DataTypeFilter allows clients to restrict the types of data tree elements
// returned in a Subscribe RPC, mirroring GetRequest.DataType semantics.
// The filter is applied to all paths in the SubscribeRequest.
// The document about gNMI DataType filter can be found at
// https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-datatype-filter.md
message DataTypeFilter {
  // Type of elements within the data tree, mirroring gnmi.GetRequest.DataType
  // (gNMI Specification Section 3.3.1).
  enum DataType {
    ALL = 0;     // All data elements (behaves as if extension were omitted).
    CONFIG = 1;  // Config (rw) only elements.
    STATE = 2;   // State (ro) only elements.
    // Data elements marked in the schema as operational. This refers to data
    // elements whose value relates to the state of processes or interactions
    // running on the device.
    OPERATIONAL = 3;
  }
  // The type of data being requested.
  // Value of ALL (0) means no filtering and behaves the same as if the
  // extension was not specified.
  DataType type = 1;
}
```

Note that `gnmi.proto` imports `gnmi_ext.proto`, so `gnmi_ext.proto` cannot
import `gnmi.proto` without introducing a circular protobuf import. The nested
`DataTypeFilter.DataType` enum therefore mirrors `gnmi.GetRequest.DataType` with
identical enumerator names, numeric values, and semantics.

### 3.2 DataType Values

The `DataTypeFilter.type` field follows the exact semantics defined for
`GetRequest.DataType` in Section 3.3.1 of the gNMI Specification:

* **`ALL` (`0`)**: All data tree elements (both configuration and state).
  Specifying `ALL` behaves identically to omitting the `DataTypeFilter`
  extension.
* **`CONFIG` (`1`)**: Only elements representing read-write configuration data
  (`config true` in YANG).
* **`STATE` (`2`)**: Only elements representing read-only state data
  (`config false` in YANG). In OpenConfig models, this includes both applied
  configuration leaves under `/state` containers and derived operational state
  leaves.
* **`OPERATIONAL` (`3`)**: Only elements representing derived operational state
  (data elements whose values relate to the state of processes or interactions
  running on the device, excluding read-only leaves that merely mirror applied
  configuration).

### 3.3 RPC Support and Scope

* **Applicable RPC:** `DataTypeFilter` applies to the `Subscribe` RPC only. It
  applies uniformly across all `Subscription` paths in the `SubscriptionList`
  and across all `SubscriptionList.Mode` values (`STREAM`, `ONCE`, and `POLL`)
  and `SubscriptionMode` values (`SAMPLE`, `ON_CHANGE`, and `TARGET_DEFINED`).
* **Initial `SubscribeRequest` only:** The extension MUST only be attached to
  the initial `SubscribeRequest` message containing a `SubscriptionList`. The
  selected filter remains in effect for the lifetime of the stream, including
  all subsequent `Poll` requests. If a client attaches `DataTypeFilter` to a
  subsequent `Poll` `SubscribeRequest`, the target MUST reject it with gRPC
  status `INVALID_ARGUMENT`.
* **Unsupported RPCs:** `GetRequest` already provides native `DataType`
  filtering via `GetRequest.type`, and `Set` and `Capabilities` do not support
  `DataType` filtering. If a client attaches `DataTypeFilter` to a `GetRequest`,
  `SetRequest`, or `CapabilityRequest`, the target MUST return gRPC status
  `INVALID_ARGUMENT`.
* **Responses:** Targets MUST NOT include `DataTypeFilter` in response messages.

### 3.4 Validation and Error Handling

* **Duplicate extensions:** A `SubscribeRequest` MUST contain at most one
  `DataTypeFilter` extension. If multiple `DataTypeFilter` extensions are
  present, the target MUST return `INVALID_ARGUMENT`.
* **Unknown enum values:** If `DataTypeFilter.type` contains an unrecognized
  numeric value outside `{0, 1, 2, 3}`, the target MUST return
  `INVALID_ARGUMENT`.
* **Optional support:** As with all gNMI extensions, implementing
  `DataTypeFilter` is optional. A target that parses extensions but does not
  support `DataTypeFilter` (or does not support a specific value such as
  `OPERATIONAL`) SHOULD return gRPC status `UNIMPLEMENTED`.

### 3.5 Interactions with Other Options and Extensions

* **`Depth` extension (tag `5`):** `DataTypeFilter` and `Depth` are orthogonal
  and composable. When both are specified, a leaf is included if and only if it
  satisfies both the `Depth` bound and the `DataTypeFilter`.
* **`ConfigSubscription` extension (tag `6`):** `DataTypeFilter` and
  `ConfigSubscription` are mutually exclusive. If both extensions are attached
  to the same `SubscribeRequest`, the target MUST reject the request with
  `INVALID_ARGUMENT`.
* **`updates_only`:** Base `updates_only` semantics remain unchanged. When
  `updates_only: true`, the target omits initial updates, sends
  `sync_response: true`, and applies `DataTypeFilter` to all subsequent updates
  and deletes.
* **`suppress_redundant` and `heartbeat_interval`:** Filtering applies to
  initial synchronization, periodic samples, heartbeats, and `ON_CHANGE`
  notifications and deletes. Targets MAY exclude filtered-out nodes from
  redundant-update diff caches and avoid subscribing to internal backing stores
  that only serve excluded data types.

### 3.6 Path and Schema Edge Cases

* **Paths yielding zero matching leaves:** If a client subscribes to a valid
  schema path whose leaves are all excluded by the active `DataTypeFilter` (for
  example, subscribing to `/interfaces/interface[name=Ethernet1]/config/enabled`
  with `type: STATE`), the target MUST NOT fail the RPC; it MUST omit updates
  for excluded leaves and still deliver `sync_response: true`. This matches
  `Get` behavior where non-matching subtrees return empty data rather than an
  error.
* **List keys:** Key predicates encoded in `PathElem.key` (for example,
  `interface[name=Ethernet1]/state/oper-status`) are part of the path identifier
  and are always preserved. Standalone `config true` list-key leaves (such as
  `/interfaces/interface[name=Ethernet1]/name` in the Section 2 model) are
  excluded when `type: STATE` or `type: OPERATIONAL`, matching `GetRequest`
  semantics.

## 4. Examples

Using the model and instance data from Section 2, consider a `SubscribeRequest`
targeting `/interfaces` with `encoding: PROTO`:

```proto
subscribe: {
  subscription: {
    path: {
      elem: { name: "interfaces" }
    }
    mode: SAMPLE
    sample_interval: 30000000000
  }
  mode: STREAM
  encoding: PROTO
}
extension: {
  data_type_filter: {
    type: STATE
  }
}
```

### 4.1 `type: STATE`

Only `config false` leaves under `/interfaces` are streamed:

* `/interfaces/interface[name=Ethernet1]/state/name = "Ethernet1"`
* `/interfaces/interface[name=Ethernet1]/state/enabled = true`
* `/interfaces/interface[name=Ethernet1]/state/mtu = 9000`
* `/interfaces/interface[name=Ethernet1]/state/oper-status = UP`
* `/interfaces/interface[name=Ethernet1]/state/counters/in-octets = 1048576`

All `/config/*` leaves and the `config true` list-key leaf
`/interfaces/interface[name=Ethernet1]/name` are omitted.

### 4.2 `type: OPERATIONAL`

Only derived operational state leaves (excluding applied-configuration mirrors
under `/state`) are streamed:

* `/interfaces/interface[name=Ethernet1]/state/oper-status = UP`
* `/interfaces/interface[name=Ethernet1]/state/counters/in-octets = 1048576`

### 4.3 `type: CONFIG`

Only `config true` leaves under `/interfaces` are streamed:

* `/interfaces/interface[name=Ethernet1]/name = "Ethernet1"`
* `/interfaces/interface[name=Ethernet1]/config/name = "Ethernet1"`
* `/interfaces/interface[name=Ethernet1]/config/enabled = true`
* `/interfaces/interface[name=Ethernet1]/config/mtu = 9000`

### 4.4 `Subscribe` (`ONCE`) Parity with `Get`

Replacing a `GetRequest` with `path: "/interfaces"` and `type: STATE`:

```proto
subscribe: {
  subscription: {
    path: {
      elem: { name: "interfaces" }
    }
  }
  mode: ONCE
  encoding: PROTO
}
extension: {
  data_type_filter: {
    type: STATE
  }
}
```

The target streams the matching `STATE` leaves across one or more
`SubscribeResponse` messages, sends `sync_response: true`, and closes the
stream, achieving full `DataType` parity with `Get` while benefiting from
streaming delivery.

## 5. Backward Compatibility and Interoperability

Per [gnmi-extensions.md](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-extensions.md),
gNMI extensions are optional for targets to implement and do not alter base RPC
semantics when omitted.

* Clients should be aware that older targets unaware of `DataTypeFilter` may
  either reject the extension with `UNIMPLEMENTED` or silently ignore unknown
  entries in `SubscribeRequest.extension` and return `ALL` data elements.
* For telemetry collectors using `type: STATE` purely as a bandwidth and target
  load optimization, silent-ignore on legacy targets degrades safely to existing
  `ALL` behavior. Clients requiring strict filtering across mixed target fleets
  should validate target support or apply defensive client-side filtering.
