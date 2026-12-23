# Changelog

## 0.2.54.3

- A Hawser crash, or a missing `token`, now shows the add-on as **failed** instead of
  just stopped.

## 0.2.54.2

- Home Assistant base image `21.1.1` → `22.0.0`: Alpine `3.24` → `3.25`, OpenSSL `3.5.10`
  ([app-base releases](https://github.com/hassio-addons/app-base/releases)).

## 0.2.54.1

- Home Assistant base image `21.1.0` → `21.1.1`: OpenSSL `3.5.9-r2`
  ([app-base releases](https://github.com/hassio-addons/app-base/releases)).

## 0.2.54

- Hawser `0.2.53` → `0.2.54`: honours `HTTPS_PROXY`/`HTTP_PROXY` for the Edge
  connection, and removes a managed env file from the host once it is no longer
  sent ([release](https://github.com/finsys/hawser/releases/tag/v0.2.54)).
- Home Assistant base image `21.0.11` → `21.1.0` (bashio `0.20.0`).

## 0.2.53.1

- Home Assistant base image `21.0.10` → `21.0.11`: Alpine `3.24.4`, tzdata `2026f`
  ([app-base releases](https://github.com/hassio-addons/app-base/releases)).

## 0.2.53

- First release: Hawser 0.2.53 in Standard mode on port 2376, on the Home Assistant
  base image 21.0.10.
