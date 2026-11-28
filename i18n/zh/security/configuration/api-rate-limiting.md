---
layout: default
title: API 速率限制
parent: 配置
nav_order: 30
---


# API 速率限制

API 速率限制通常用于限制用户在设定时间段内可以进行的 API 调用次数，从而帮助管理 API 流量速率。出于安全目的，速率限制功能通过限制失败的登录尝试，有可能防御拒绝服务（DoS）攻击或旨在通过试错获取访问权限的重复登录尝试。

你可以选择配置 Security 插件以进行用户名速率限制、IP 地址速率限制或两者兼用。这些配置在 `config.yml` 文件中进行。有关每种速率限制配置的信息，请参阅以下部分。


## 用户名速率限制

用户名速率限制配置按用户名限制登录尝试。当登录失败时，该用户名将被阻止在网络中的任何机器上使用。以下示例显示了为用户名速率限制配置的 `config.yml` 文件设置：

```yml
auth_failure_listeners:
      internal_authentication_backend_limiting:
        type: username
        authentication_backend: internal
        allowed_tries: 3
        time_window_seconds: 60
        block_expiry_seconds: 60
        max_blocked_clients: 100000
        max_tracked_clients: 100000
```
{% include copy.html %}

下表描述了此类配置的各个设置。

| 设置 | 描述 |
| :--- | :--- |
| `type` | 速率限制的类型。在这种情况下为 `username`。 |
| `authentication_backend` | 内部后端。输入 `internal`。 |
| `allowed_tries` | 在登录尝试被阻止之前允许的登录尝试次数。请注意，增加此数字会增加堆使用量。 |
| `time_window_seconds` | 强制执行 `allowed_tries` 值的时间窗口。例如，如果 `allowed_tries` 为 `3` 且 `time_window_seconds` 为 `60`，则用户名在 60 秒时间段内有 3 次成功登录的尝试机会，之后登录尝试将被阻止。 |
| `block_expiry_seconds` | 登录失败后登录尝试保持被阻止的时间窗口。此时间过后，登录被重置，用户名可以再次尝试登录。 |
| `max_blocked_clients` | 被阻止用户名的最大数量。这限制了堆使用量以避免潜在的 DoS 攻击。 |
| `max_tracked_clients` | 跟踪的失败登录尝试用户名的最大数量。这限制了堆使用量以避免潜在的 DoS 攻击。 |


## IP 地址速率限制

IP 地址速率限制配置按 IP 地址限制登录尝试。当登录失败时，用于登录的机器的特定 IP 地址将被阻止。

配置 IP 地址速率限制涉及两个步骤。首先，在 `config.yml` 文件的 `http_authenticator` 部分将 `challenge` 设置设置为 `false`：

```yml
http_authenticator:
  type: basic
  challenge: false
```

有关此设置的更多信息，请参阅 [HTTP 基本身份验证]({{site.url}}{{site.baseurl}}/security/authentication-backends/basic-authc/)。

其次，配置 IP 地址速率限制设置。以下示例显示了完整的配置：

```yml
auth_failure_listeners:
      ip_rate_limiting:
        type: ip
        allowed_tries: 1
        time_window_seconds: 20
        block_expiry_seconds: 180
        max_blocked_clients: 100000
        max_tracked_clients: 100000
```
{% include copy.html %}

下表描述了此类配置的各个设置。

| 设置 | 描述 |
| :--- | :--- |
| `type` | 速率限制的类型。在这种情况下为 `ip`。 |
| `allowed_tries` | 在登录尝试被阻止之前允许的登录尝试次数。请注意，增加此数字会增加堆使用量。 |
| `time_window_seconds` | 强制执行 `allowed_tries` 值的时间窗口。例如，如果 `allowed_tries` 为 `3` 且 `time_window_seconds` 为 `60`，则 IP 地址在 60 秒时间段内有 3 次成功登录的尝试机会，之后登录尝试将被阻止。 |
| `block_expiry_seconds` | 登录失败后登录尝试保持被阻止的时间窗口。此时间过后，登录被重置，IP 地址可以再次尝试登录。 |
| `max_blocked_clients` | 被阻止 IP 地址的最大数量。这限制了堆使用量以避免潜在的 DoS 攻击。 |
| `max_tracked_clients` | 跟踪的失败登录尝试 IP 地址的最大数量。这限制了堆使用量以避免潜在的 DoS 攻击。 |
