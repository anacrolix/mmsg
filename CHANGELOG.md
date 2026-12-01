# Changelog

All notable changes to [anacrolix/mmsg](https://github.com/anacrolix/mmsg) are documented in this file.

## [v1.2.0] - 2026-12-02

Receiving no longer allocates per message: the sender is reported as a `netip.AddrPort`, and the
`net.Addr` is only built if you ask for it.

**Breaking changes:**

- `Message.Addr` is now a method instead of a field. It builds the `net.Addr` on first call and
  keeps it. Replace `m.Addr` with `m.Addr()`, or use `m.AddrPort` (`ad645b8`)
- `Conn` is no longer comparable, since it now keeps a reusable message buffer (`bbaa49b`)

**Behaviour changes:**

- A `Conn`'s receive methods must not be called concurrently with each other (`bbaa49b`)

Changes:

- Add `Message.AddrPort` (and `socket.Message.AddrPort`, `socket.NetAddrToAddrPort`), filled in on
  every receive at no cost. Batch receives go from 3 allocations and about 1.6 KB per message to
  none unless `Addr` is called (`bbaa49b`, `ad645b8`)
- Single-datagram reads on a `*net.UDPConn` use `ReadFromUDPAddrPort` (`bbaa49b`)
- Tests use go-quicktest/qt (#2, `9145226`)
