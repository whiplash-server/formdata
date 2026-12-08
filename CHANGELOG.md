# Changelog

## 1.0.0

- Read `multipart/form-data` bodies a piece at a time, writing files to a private per-request directory under limits on size, parts, files, fields and a shared disk budget, and deleting what the handler does not keep.
- Serve Whiplash upload routes, refuse cross-site uploads, and keep files without ever replacing an existing one.
