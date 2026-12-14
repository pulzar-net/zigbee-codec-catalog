# zigbee-codec-catalog

[![CI](https://github.com/pulzar-net/zigbee-codec-catalog/actions/workflows/ci.yml/badge.svg)](https://github.com/pulzar-net/zigbee-codec-catalog/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/pulzar-net/zigbee-codec-catalog?label=release)](https://github.com/pulzar-net/zigbee-codec-catalog/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Every device definition of
[zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters),
the device library behind Zigbee2MQTT, as a **self-contained codec that any
JavaScript engine runs**: no Node, no npm, no zigbee-herdsman installed. Over
4,600 Zigbee devices, quirks included, decoded by the library's own
converters, unchanged.

It is how [Pulzr Net](https://app.pulzr.net) understands a Zigbee device
paired through a [PulzrOS](https://oss.pulzr.net/PulzrOS/) gateway, and it
works the same in your own gateway, cloud or sandbox.

**[Docs](https://oss.pulzr.net/zigbee-codec-catalog/)** ·
**[The format](FORMAT.md)** ·
**[Releases](https://github.com/pulzar-net/zigbee-codec-catalog/releases)** ·
**[Served files](https://oss.pulzr.net/zigbee-codec-catalog/versions.json)**

## From a radio frame to a reading

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/codec-decode-dark.svg">
  <img alt="A Zigbee sensor reports to pulzr-edge-zigbee on a PulzrOS gateway, which forwards the interview and each frame to Pulzr Net. There identify.js picks the definition (lumi / WSDCGQ11LM), the codec built from a zigbee-codec-catalog release decodes the frame, and the reading { temperature: 21.5 } goes to the device page, dashboards and alerts." src="docs/images/codec-decode-light.svg">
</picture>

1. **The device joins a PulzrOS gateway.** Plug a Zigbee dongle into the
   gateway and the gateway names it. Accept it in Pulzr Net and
   [pulzr-edge](https://github.com/pulzar-net/pulzr-edge)'s Zigbee module
   forms a network on it. The module runs the coordinator on
   [zigbee-bridge](https://github.com/pulzar-net/zigbee-bridge)'s host stack.
   It records what each device says when it joins (its interview), then
   forwards every ZCL frame as received. The gateway does not decode them.
2. **Pulzr Net identifies it.** `identify.js` is the library's own lookup,
   not a reimplementation. It reads the interview and answers which
   definition the device is, for example `lumi / WSDCGQ11LM`.
3. **The codec decodes it.** The codec is the shared prelude, the
   definition's device module and one line. It turns each frame into named
   readings, such as `{ temperature: 21.5 }`. Those readings fill the
   device's page, dashboards, history and alerts.
4. **Commands go the other way.** `encodeDownlink` runs a setting, a
   command or the device's configure (bindings and reporting, at join)
   through the definition's own code. It answers with the frames to send,
   which Pulzr Net hands to the gateway as `zigbee.zcl` commands for the
   coordinator to send.

Pulzr Net runs these codecs in its sandboxed engine, in a pool of their
own. Nothing here is specific to Pulzr: any JavaScript engine, QuickJS
included, runs the same files.

## Releases

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/codec-release-dark.svg">
  <img alt="Each zigbee-herdsman-converters release is bundled with esbuild, tested in QuickJS against Node, and published immutably at oss.pulzr.net and as a GitHub release, read by Pulzr Net and by any JavaScript engine." src="docs/images/codec-release-light.svg">
</picture>

Each release of zigbee-herdsman-converters becomes a release here on the day
it comes out, named after it. Files never change once published.

| File | What |
|---|---|
| `prelude.js` | the library's shared code, zigbee-herdsman and the codec runtime |
| `vendors/<module>.js` | one device module of the library (`lumi`, `ikea`, `tuya`, ...) |
| `identify.js` | with the prelude, the library's lookup: an interview to a definition |
| `catalog.json` | every definition: module, model, vendor, description, model ids, fingerprints |
| `previews/<module>.json` | each definition's readings, and its settings and controls as JSON Schema |
| `SHA256SUMS`, `manifest.json` | checksums, and the library and builder versions |

The newest ten are served at
`https://oss.pulzr.net/zigbee-codec-catalog/v/<version>/`, and every release
stays on GitHub as a tarball with its `SHA256SUMS`. [FORMAT.md](FORMAT.md)
has every file and the codec interface in full.

## Quick start

### In Pulzr

1. Plug a Zigbee dongle (Home Assistant Connect ZBT-1, SONOFF ZBDongle-E or
   -P, ConBee, SLZB-07) into a PulzrOS gateway. Accept the
   notification, or choose **Set Up Zigbee Network** from the radio's menu
   in the console. This installs the Zigbee add-on if the gateway lacks it.
2. In **Devices > Device Library**, open the Zigbee tab, find the device
   by name or the model off its label, and choose **Add as a Device Type**.
3. Permit joining on the gateway and pair the device. Its readings appear
   on its page.

Want something the library doesn't report? Give the device type an overlay,
`afterDecode(result, input)`, which receives the library's result and
returns it changed. See [Device library](https://app.pulzr.net/docs/device-library).

### In your own code

In Node, with nothing installed:

```js
import vm from 'node:vm'

const base = 'https://oss.pulzr.net/zigbee-codec-catalog/v/26.137.0'
const get = async (file) => (await fetch(`${base}/${file}`)).text()
const run = (code) => { const ctx = vm.createContext({}); vm.runInContext(code, ctx); return ctx }

// What the coordinator learned when the device joined
const interview = {
  ieee: '00158d0001a2b3c4', type: 'end_device', manufacturer_code: 4151,
  manufacturer_name: 'LUMI', model_id: 'lumi.weather', power_source: 3,
  endpoints: [{ id: 1, profile: 260, device_id: 24321, in: [0, 3, 1026, 1029, 1027], out: [0, 4] }],
}

const prelude = await get('prelude.js')

// 1. Which definition is it? The library's own lookup.
const identify = run(prelude + '\n' + await get('identify.js'))
const { data: { module, model } } = await identify.decodeUplink({ zigbee: { interview } })
console.log(module, model)  // lumi WSDCGQ11LM

// 2. Its codec: the prelude, its device module, and one line.
const codec = run([prelude, await get(`vendors/${module}.js`),
  `globalThis.__zcc.use(${JSON.stringify(module)}, ${JSON.stringify(model)})`].join('\n'))

// 3. Decode a temperature report (cluster 1026, endpoint 1).
const { data } = await codec.decodeUplink({
  zigbee: { interview, frame: 'GCoKAAApZgg=', endpoint: 1, cluster: 1026 },
})
console.log(data)  // { temperature: 21.5 }
```

`node:vm` keeps the example short, but it is not a security boundary. To
run codecs you don't trust, use an engine with memory and time limits, as
[`test/sandbox.ts`](test/sandbox.ts) does with QuickJS. A device the library
doesn't know gets `{data: null}` from the lookup. Use the definition the
library would generate from its clusters, `globalThis.__zcc.useGenerated()`,
for it instead (FORMAT.md, "Assembling a codec").

## Why

The library is the most complete record of how Zigbee devices behave. Many
of its definitions carry quirks no standard describes, such as Tuya's
datapoints on 0xEF00 and Aqara's structures in the Basic cluster. But it is
JavaScript written for Node. A gateway written in another language, a cloud
that decodes frames in a sandbox, or a device with a small embedded engine
cannot load it as it is. These codecs carry it there without rewriting a
line of it.

## How it is checked

On every release, before anything is published:

- **Golden tests.** Recorded interviews and frames from an Aqara sensor
  (including its 0xFF01 heartbeat), an IKEA bulb, a Tuya presence sensor, a
  Philips Hue motion sensor and a device the library does not know. Each is
  decoded, configured and commanded through codecs assembled from the
  release's own files, in QuickJS.
- **The lookup, both ways.** `identify.js` runs in QuickJS from the
  release's files and is compared with the same lookup in Node, for every
  model id and fingerprint of every definition.

The suite prints what each codec costs: size, load time, heap and time per
call.

## Develop

```sh
npm ci
npm test            # build a release from the pinned library and test it
npm run build       # write it to site/v/<version>/
```

The library version is the `zigbee-herdsman-converters` devDependency; the
release workflow installs each new upstream release in its place. The docs
site is in `docs/` (Starlight), and its overview page is this README.

## Related

- [pulzr-edge](https://github.com/pulzar-net/pulzr-edge): the PulzrOS
  daemon whose Zigbee module forwards the frames these codecs decode
- [zigbee-bridge](https://github.com/pulzar-net/zigbee-bridge): the Zigbee
  host stack in Rust under that module
- [zwave-config-catalog](https://github.com/pulzar-net/zwave-config-catalog):
  the same idea for Z-Wave JS's device configuration
- [PulzrOS](https://github.com/pulzar-net/PulzrOS): the open gateway OS

## License

MIT, as zigbee-herdsman-converters is. The published codecs contain
zigbee-herdsman-converters and zigbee-herdsman (both MIT, by Koen Kanters and
contributors); their licenses are in each release's tarball. Maintained by
[Pulzr](https://github.com/pulzar-net).
