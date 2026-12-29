# Changelog

## 0.1.4

For Blood 0.0.26. It does the same as 0.1.3, which is the one for Blood 0.0.23.

## 0.1.3

For Blood 0.0.23. It does the same as 0.1.2, which is the one for Blood 0.0.19.

## 0.1.2

- Security: `redact` left the value in the copy when the key was between quotes, after a dot (`agent.token`) or inside `{ }`, and part of it when it had several lines. It blanks what follows a commented out `key =` too.

## 0.1.1

For Blood 0.0.23. It does the same as 0.1.0, which is the one for Blood 0.0.19.

## 0.1.0

First version, ported from ams-term's `backup.rs`.
