# Contributing

- Format with `shfmt -i 4 -ci -d -w binge`
- Check with `shellcheck -s sh -o all -e 2250,2312 binge`
- Keep it POSIX `sh`, and bump `version_number`
- Every line binge says belongs in the `host` function
- New sources need a search and a load function. Only add sources that have the right to share what they stream.
