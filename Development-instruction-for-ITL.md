# Development instruction 

## Installing and veryfying

1. Install Golem according to the [instruction](https://github.com/golemfactory/yagna/blob/provider-developer-docs-for-itl/docs/provider/overview.md#installation) using `pre-rel-v0.13.0-rc10`.
2. Configure PCI pass-through
3. Install `ya-runtime-wm-nvidia` using [instruction](https://github.com/golemfactory/ya-runtime-vm-nvidia#installation)
4. Run provider to verify ([instruction](https://github.com/golemfactory/yagna/blob/provider-developer-docs-for-itl/docs/provider/installing-exeunit.md#verifying-if-exeunit-is-visible-for-agent))

## Important configuration

The list of directories used by Provider is listed [here](https://github.com/golemfactory/yagna/blob/provider-developer-docs-for-itl/docs/provider/overview.md#provider-directories).
Only 2 directories should be persistent:
- Yagna data directory
- Provider data directory


