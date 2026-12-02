# QuickMonitor

Monitor your system from the CLI.

## Requirements

- CMake 3.25 or newer
- A C++17-capable compiler
- Ninja (required by the provided presets)

## Build

The project defines `debug` and `release` presets, which use separate build trees under
`build/debug/` and `build/release/`.

From the project root:

```bash
cmake --preset debug
cmake --build --preset debug
```

Use `--preset release` for an optimized build. The `debug` preset exports
`compile_commands.json` to `build/debug/` for editor and language-server integration.

### Build configuration

`CMakeLists.txt` sets:

- C++17, with compiler extensions disabled
- `include/` as a private include directory of the `quickmonitor` target
- `-Wall -Wextra -Wpedantic` when the compiler is GCC or Clang

## Run

```bash
./build/debug/quickmonitor
```

For the release build, use `./build/release/quickmonitor`.

## Clean

Remove compiled artifacts while keeping the CMake configuration:

```bash
cmake --build --preset debug --target clean
```

To remove the entire build tree, including the cache and both presets' output:

```bash
cmake -E rm -rf build
```

## Project layout

| Path                    | Purpose                                       |
| ----------------------- | --------------------------------------------- |
| `src/main.cpp`          | CLI entry point                               |
| `include/quickmonitor/` | Public headers (currently a placeholder)      |
| `tests/`                | Test suite (currently a placeholder)          |
| `CMakeLists.txt`        | Target and compiler configuration             |
| `CMakePresets.json`     | `debug` and `release` configure/build presets |
| `LICENSE`               | GNU General Public License v3.0               |

## Tests

No test suite is configured yet. `tests/` is an empty placeholder and CTest is not enabled.

## License

Distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
