## [libstc++ Debug Mode](https://gcc.gnu.org/onlinedocs/libstdc++/manual/debug_mode.html)

`CPPFLAGS=-D_GLIBCXX_DEBUG`

You can add that exact line before a call to `configure` or to the `.travis.yaml` in the `env` section of a builder.  Note that Debug Mode has major performance implications, so it shouldn't be enabled on any Travis builder that produces a Docker image.