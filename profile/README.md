# MOOS External Interface (MEI)

**Interfaces that connect MOOS-IvP autonomy to everything outside the MOOSDB.**

MOOS-IvP is an excellent autonomy stack, but it speaks one language: MOOSDB
variables. Real vehicles and real operations need MOOS to talk to ROS 2 nodes,
ArduPilot autopilots, third-party command-and-control systems, TAK, and DDS
standards such as UMAA. MEI is a suite of small, focused bridges that do this
without forcing you to adopt one monolithic integration layer.

---

## Why a suite and not one package

Each integration serves a different user, so each is its own package.

- **The MOOSDB is the contract between packages.** MEI packages exchange data
  through MOOS variables and do not depend on each other's code. Run one,
  several, or all of them. The small socket libraries they need are bundled
  into each package. The one exception is MEI: Agent's `c2agent`, a client of
  the MEI: API wire protocol (a pinned copy of its `.proto`, not its code);
  its `pAgent` follows the MOOSDB contract like every other package.
- **Use only what you need.** A TAK deployment does not pull in a MAVLink
  driver. An API integration does not pull in DDS.
- **Safe by default.** Commanding is opt-in or allowlisted per package. Where a
  package commands a vehicle it fails safe: a stale helm stops the MAVLink
  bridge, the TAK joystick has a deadman timer, and the API has a configurable
  lost-link action. Agents are read-only by default: pAgent writes are
  allowlisted, and c2agent commands need operator confirmation.
- **Built for the MOOS loop.** Single-threaded, non-blocking, driven from
  `Iterate()`. Linux targets.

```
   EXTERNAL WORLD                                     VEHICLE SIDE

 ┌────────────────┐
 │ ROS 2 / Python │◄──────┐
 │ / C++ clients  │       │
 └────────────────┘       │
 ┌────────────────┐   ┌───┴──────────┐
 │ 3rd-party C2   │◄──┤  MEI: API    │
 └────────────────┘   └───┬──────────┘
 ┌────────────────┐   ┌───┴──────────┐        ┌─────────┐        ┌──────────────┐
 │ ATAK / WebTAK  │◄──┤  MEI: TAK    ├───────►│         │◄───────┤ MEI: MAVLink ├──► ArduPilot / PX4
 └────────────────┘   └───┬──────────┘        │ MOOSDB  │        └──────────────┘
 ┌────────────────┐   ┌───┴──────────┐        │         │
 │ DDS / UMAA     │◄──┤  MEI: DDS    ├───────►│         │──► pHelmIvP (autonomy)
 └────────────────┘   └───┬──────────┘        │         │
 ┌────────────────┐   ┌───┴──────────┐        │         │
 │ Any TCP client │◄──┤ MEI: Gateway ├───────►│         │◄───────┐
 └────────────────┘   └──────────────┘        └─────────┘        │
 ┌────────────────┐   ┌──────────────┐                       ┌────┴─────────┐
 │ C2 operator,   │◄──┤ MEI: Agent   ├──► MEI: API (above)   │ MEI: Agent   │
 │ AI clients     │   │ c2agent      │    proposals only     │ pAgent (AI   │
 └────────────────┘   └──────────────┘                       │ monitor)     │
                                                             └──────────────┘
```

---

## The packages

| Package | What it does | Typical user | Status |
|---|---|---|---|
| [**MEI: Gateway**](https://github.com/moos-external-interface/moos-ivp-gateway) | Shares MOOS variables with ROS 2 and other non-MOOS programs over TCP and Protocol Buffers. Includes a ROS 2 client and Python and C++ client libraries | Teams bridging ROS 2 or custom software to MOOS | Field-tested; wire protocol v1.0.0 frozen; ROS 2 Humble and Jazzy |
| [**MEI: MAVLink**](https://github.com/moos-external-interface/moos-ivp-mavlink) | MOOS-IvP as the backseat driver for any MAVLink autopilot | Vehicle builders and integrators | ArduRover validated on hardware and in SITL; ArduCopter in SITL only |
| [**MEI: API**](https://github.com/moos-external-interface/moos-ivp-api) | A vendor-neutral command-and-control interface: telemetry out, validated commands in | C2 platform vendors and programs | Automated end-to-end suite (32 scenarios) |
| [**MEI: TAK**](https://github.com/moos-external-interface/moos-ivp-tak) | Puts MOOS vehicles on a TAK map and accepts waypoints and routes from TAK users | TAK operators and defense customers | Field-tested |
| [**MEI: DDS**](https://github.com/moos-external-interface/moos-ivp-dds) | Translates between DDS and MOOS, starting with UMAA MO ICD v6.0 messages | UMAA and DDS integrators | Early development |
| [**MEI: Agent**](https://github.com/moos-external-interface/moos-ivp-agent) | AI agents that monitor vehicles through the MOOSDB (`pAgent`, which also runs with no model at all) or help a C2 operator command them through MEI: API (`c2agent`), with every command confirmed by the operator. Claude, OpenAI or local open models (Ollama) | Labs and C2 operators | v1.0 with MEI: API v2.0: simulation-tested (13 MOOS scenarios, red-team suite, model matrix); first on-water test (Blue Boat) next |
| [**lib_posix_comms**](https://github.com/moos-external-interface/lib_posix_comms) | Shared non-blocking socket classes (TCP, TLS, UDP multicast) | Bundled into MEI: API and MEI: TAK | Versioned separately, v1.0.1 |
| [**lib_gateway_tcp**](https://github.com/moos-external-interface/lib_gateway_tcp) | TCP client and server for Protocol Buffer messages, built on Boost.Asio | Bundled into MEI: Gateway | Versioned separately, v1.0.0 |

### What is in each package

| Package | Repositories | Bundled library |
|---|---|---|
| MEI: Gateway | [`moos-ivp-gateway`](https://github.com/moos-external-interface/moos-ivp-gateway), [`protobuf_client`](https://github.com/moos-external-interface/protobuf_client) (ROS 2 client and message package), [`gateway_clients`](https://github.com/moos-external-interface/gateway_clients) (Python and C++) | `lib_gateway_tcp` |
| MEI: MAVLink | [`moos-ivp-mavlink`](https://github.com/moos-external-interface/moos-ivp-mavlink) | none |
| MEI: API | [`moos-ivp-api`](https://github.com/moos-external-interface/moos-ivp-api) | `lib_posix_comms` |
| MEI: TAK | [`moos-ivp-tak`](https://github.com/moos-external-interface/moos-ivp-tak), [`atak-plugins`](https://github.com/moos-external-interface/atak-plugins) | `lib_posix_comms` |
| MEI: DDS | [`moos-ivp-dds`](https://github.com/moos-external-interface/moos-ivp-dds) | none |
| MEI: Agent | [`moos-ivp-agent`](https://github.com/moos-external-interface/moos-ivp-agent) (`pAgent`, `c2agent`) | none (c2agent pins MEI: API's `.proto`) |

---

## MEI: Gateway

A general-purpose door into the MOOSDB. `iMOOSGateway` is a TCP server that
forwards the MOOS variables you list to external clients and accepts variables
back, using Protocol Buffers. `iMOOSClient` is the inverse, for a vehicle that
connects out to a central server. The ROS 2 client (`protobuf_client`) turns
that traffic into ROS 2 topics, and `gateway_clients` offers the same to Python
and C++ programs.

```
 ROS 2 node  (protobuf_client)  ──┐
 Python app  (gateway_clients)  ──┼──TCP/protobuf──►  iMOOSGateway ◄──► MOOSDB
 C++ app     (gateway_clients)  ──┘                    (forward / block lists, heartbeats)
```

Use it when something that is not MOOS needs to read or write MOOS variables.

## MEI: MAVLink

`iMavlinkBridge` publishes autopilot telemetry as standard `NAV_*` variables and
turns the helm's `DESIRED_HEADING` and `DESIRED_SPEED` into MAVLink guided-mode
commands. The autopilot keeps low-level stabilization and navigation authority.
Commanding is off by default, and arming and mode changes stay manual unless you
opt in.

```
 pHelmIvP ──► DESIRED_HEADING/SPEED ──► iMavlinkBridge ──MAVLink UDP──► ArduPilot
                                              ▲                              │
                                              └────── NAV_* / MAVLINK_* ◄────┘
```

## MEI: API

`iC2Gateway` gives an external C2 system one clean interface to a MOOS vehicle,
using length-prefixed protobuf messages over TCP.

- **Out:** capabilities, navigation state, vehicle health, alerts, and the
  status of every command as it moves from issued to completed.
- **In:** stop, goto, traverse, loiter, station-keep, convoy, hold, geofence,
  and operator commands. Every command is checked against a per-vehicle
  allowlist that denies by default.
- **Also:** contact and obstacle injection, lost-link policy, and arm, disarm
  and mode requests for autopilot-equipped vehicles.

```
 C2 client ◄──TCP──► ClientLink ──► CommandManager ──► MOOSDB ──► pHelmIvP
                         │              (allowlist, lifecycle)       │
                         └──── CommandStatus ◄── helm feedback ◄─────┘
```

## MEI: TAK

`iTAKBridge` connects a MOOS vehicle to a TAK Server. The vehicle appears on
ATAK and WebTAK, and TAK users can send go-to points and routes to it. It
connects by anonymous TCP for outbound-only use, or by mutual TLS for
bidirectional traffic. **UMVTool** is an optional ATAK plugin that shows vehicle
health and sends deploy and stop commands from inside ATAK.

```
 ATAK / WebTAK ◄──► TAK Server ◄──CoT (TCP or TLS)──► iTAKBridge ◄──► MOOSDB
        ▲                                                  ▲
        └────────── UMVTool plugin (health, deploy/stop) ──┘
```

## MEI: DDS

`pDDSBridge` translates between DDS and MOOS so a MOOS-IvP vehicle can take part
in a DDS-based architecture. The first profile targets the Unmanned Maritime
Autonomy Architecture (UMAA) MO ICD v6.0: global vector control with the full
command state machine, plus pose and speed status reports.

The design separates a generic DDS-to-MOOS engine from a thin UMAA overlay, so
other DDS profiles can reuse the engine. One binary can act as the commanding
side, the vehicle side, or both.

```
 UMAA consumer ◄──DDS──► [ UMAA overlay ] ◄──► [ generic engine ] ◄──► MOOSDB
   (commands, status)     types, state          participants,
                          machine, sessions     threading, FSM
```

This package is early. Expect the scope to grow service by service.

## MEI: Agent

AI agents for MOOS-IvP. The model is a configuration choice: Claude, OpenAI,
or a local open model through Ollama (or any OpenAI-compatible server).

- **`pAgent`** is a MOOS app. Its deterministic alert rules ("helm not
  driving while deployed", "navigation stale") run every `Iterate()` with **no
  model or network**, so it can run onboard and keep working through a lost
  link. With a model, it also posts a one-line status summary and answers
  operator questions (`AGENT_QUERY`), for one vehicle or, on the shoreside, a
  whole fleet. The model runs off the MOOS thread, so `Iterate()` never
  blocks, and `AGENT_ENABLE=false` stops it at once. An opt-in write mode
  posts a short allowlist of mission-level variables (such as
  `RETURN=true`), rate limited; `DESIRED_*`, arm, disarm and mode variables
  can never be allowlisted.
- **`c2agent`** sits next to a C2. It watches each vehicle's MEI: API gateway
  as an observer (it cannot command or affect lost-link while watching) and
  offers its tools over MCP to AI clients such as Claude Code and Codex, or
  to a chat pane in MEI: API's web C2. Every action (stop, hold, return,
  goto, relative move, traverse, loiter, station-keep, convoy, geofence)
  becomes a proposal that only an operator confirms, from a terminal or by
  sliding a card; the command then carries that operator's id. It knows
  which vehicles work together (formations, team surveys, convoys) and warns
  before a command would break a team task. It needs MEI: API v2.0.

```
 Operator ──confirm──┐
 AI client ────MCP──►├─ c2agent ──observer / controller──► iC2Gateway ──► MOOSDB
 web C2 chat pane ───┘  (proposals, policy, audit)                         ▲
                                                             pAgent ◄─────┘ (rules, AI)
```

## lib_posix_comms

Small, non-blocking POSIX socket classes for use inside a MOOS `Iterate()` loop:
TCP client and server, TLS client with certificate authentication, and UDP
multicast receive. No threads, no callbacks, no exceptions. The caller owns the
loop. It is versioned in its own repository and bundled, as a pinned copy, into
MEI: API and MEI: TAK.

## lib_gateway_tcp

A TCP client and server for length-delimited Protocol Buffer messages, built on
Boost.Asio. It is the transport under MEI: Gateway, on both the MOOS side and
the ROS 2 side. It is versioned in its own repository and bundled, as a pinned
copy, into the Gateway's MOOS applications and its ROS 2 client.

---

## Which package do I need?

| I want to... | Use |
|---|---|
| Read or write MOOS variables from ROS 2 or my own code | MEI: Gateway |
| Drive an ArduPilot or PX4 vehicle from the MOOS helm | MEI: MAVLink |
| Let a C2 system command and monitor my vehicle | MEI: API |
| See my vehicle in ATAK or send it waypoints from TAK | MEI: TAK |
| Connect MOOS to a DDS or UMAA system | MEI: DDS |
| Let an AI agent monitor my vehicles, or command them through a C2 | MEI: Agent |

Packages combine freely. A vehicle running MEI: MAVLink and MEI: API exposes
arm, disarm, and mode control to a C2 purely through MOOS variables.

## Licensing and contact

MEI was developed at the MIT Department of Mechanical Engineering, Marine Autonomy Lab and the AUV Lab.
Licensing is handled through the MIT Technology Licensing Office
(tlo@mit.edu). Each package is licensed separately.

Technical contact: Michael DeFilippo (mikedef@mit.edu).

These repositories have a single maintainer and do not currently accept external
contributions.
