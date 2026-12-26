# Changelog

## 0.1.2

- Security: `redact` left the value in the copy when the key was between quotes, after a dot (`agent.token`) or inside `{ }`, and part of it when it had several lines. It blanks what follows a commented out `key =` too.

## 0.1.0

First version, ported from ams-term's `backup.rs`.
