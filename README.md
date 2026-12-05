# heroku-buildpack-slim

Tiny buildpack intended as the **last** buildpack in the chain for Elixir
apps that run from a `mix release` built during the build (via
`elixir_buildpack.config` `release=true` or a compile hook).

It deletes build-time-only artifacts from the slug: the Erlang/Elixir
toolchain (`.platform_tools`), `deps/`, compiled beams outside the release
(`_build/prod/lib`), and hex/mix caches. The release bundles its own ERTS
and all application beams, so none of these are needed at runtime.

Not for mix-mode deployments (where the toolchain and `_build` are
required at runtime).
