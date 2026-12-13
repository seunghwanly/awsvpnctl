# Troubleshooting

## Doctor First

대부분은 먼저 doctor를 보면 돼요. 설치, sudoers, LaunchAgent, Hammerspoon, profile, AWS SSO token, live VPN state를 한 번에 확인해요.

```bash
awsvpnctl doctor
```

## openvpn Build Failed

`Formula/openvpn-aws.rb`는 OpenVPN 2.6.12 소스에 SAML patch를 적용하고 Homebrew의 `openssl@3`, `lz4`, `lzo`, `pkcs11-helper`에 링크해요. 빌드에는 Xcode Command Line Tools와 `docutils`, `pkg-config`가 필요해요.

Homebrew build log:

```bash
ls ~/Library/Logs/Homebrew/openvpn-aws
```

patch는 [aws-vpn-client/aws-vpn-client](https://github.com/aws-vpn-client/aws-vpn-client)에서 받아요. patch 다운로드나 checksum 단계에서 실패하면 이 저장소의 파일이 바뀌었는지 확인해요.

AWS가 SAML patch와 맞지 않는 방식으로 protocol을 바꾸면 upstream patch 갱신이 필요할 수 있어요.

## Browser Login Hangs

브라우저가 SSO 완료 후 아래 주소로 POST해야 해요.

```text
http://127.0.0.1:35001
```

방화벽, Little Snitch, 보안 도구가 localhost callback을 막는지 확인해요.

다른 프로그램이 같은 포트를 쓰고 있어도 인증을 받을 수 없어요. 공식 AWS VPN Client.app도 SAML 응답을 이 포트로 받으니, 두 도구로 동시에 로그인하지 않아요.

```bash
lsof -nP -iTCP:35001 -sTCP:LISTEN
```

## SAML Response Rejected

증상:

```text
openvpn authentication failed: SAML response was rejected
```

확인:

```bash
awsvpnctl logs dev
```

가능한 원인:

- 오래된 SAML response 재사용
- 잘못된 `.ovpn`
- AWS Client VPN endpoint 설정 변경
- IdP session/token 만료

다시 시도:

```bash
awsvpnctl connect dev
```

## AUTH_FAILED,Invalid username or password

`.ovpn`에 `auth-federate`가 있는지 확인해요.

```bash
grep auth-federate etc/profiles/dev.ovpn
```

## LaunchAgent Not Loaded

```bash
launchctl print gui/$(id -u)/com.awsvpnctl.daemon
```

`awsvpnctl doctor`가 `auto-reconnect paused`라고 알려 주면 고장이 아니에요. `awsvpnctl daemon stop`이나 `awsvpnctl exit`으로 직접 멈춘 상태예요. 이 상태는 재부팅해도 유지돼요.

다시 켜거나 재로드하려면:

```bash
awsvpnctl daemon restart
```

`daemon restart`는 pause를 풀고 LaunchAgent를 다시 로드해요. 직접 `launchctl`로 다루려면:

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.awsvpnctl.daemon.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.awsvpnctl.daemon.plist
```

pause 상태에서는 `launchctl bootstrap`만으로 데몬이 유지되지 않아요. 데몬이 시작하자마자 pause를 확인하고 종료해요.

source checkout 프로젝트가 `~/Documents`, `~/Desktop`, `~/Downloads` 아래 있으면 macOS privacy policy 때문에 background access가 막힐 수 있어요. 개발용 checkout은 `~/dev/awsvpnctl` 같은 경로를 권장해요.

## Status Says Connected But VPN Is Down

최신 버전은 process 존재만으로 connected라고 보지 않고 `utun` 상태까지 확인해요.

상태가 꼬였으면:

```bash
awsvpnctl reconcile
awsvpnctl status
```

## Log Permission Denied

이전 버전에서 root-owned log가 생긴 경우가 있어요.

```bash
awsvpnctl logs dev
```

최신 버전은 sudo runner로 log ownership을 복구하거나 fallback read를 시도해요.

## Hammerspoon Menu Not Updated

`awsvpnctl doctor`의 `hammerspoon menubar` 항목이 `stale link`이면 링크가 지워진 옛 버전을 가리키고 있어요. `brew upgrade` 뒤에 생길 수 있고, 아래 명령으로 복구해요.

```bash
awsvpnctl setup --skip-import
```

링크가 정상이면 Hammerspoon에서 `Reload Config`를 실행하거나 앱을 재시작해요.

```bash
killall Hammerspoon
open -a Hammerspoon
```
