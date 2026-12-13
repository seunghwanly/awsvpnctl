# Uninstall

## Stop Everything First

```bash
awsvpnctl exit
```

`uninstall`은 연결된 VPN을 끊지 않아요. 먼저 `exit`으로 데몬을 내리고 모든 profile을 끊어요. `exit`은 sudoers가 있어야 OpenVPN process를 끝낼 수 있으니 `uninstall`보다 먼저 실행해요.

## Remove Runtime Integrations

```bash
awsvpnctl uninstall
```

제거 대상:

- LaunchAgent
- Hammerspoon symlink
- Hammerspoon awsvpnctl config
- sudoers fragment
- shell rc PATH entry

보존 대상:

- `etc/profiles/*.ovpn`
- `etc/config.json`
- `log/`
- Homebrew package/tap

## Remove Homebrew Packages

```bash
brew uninstall awsvpnctl
brew uninstall openvpn-aws
```

`openvpn-aws`와 함께 설치된 라이브러리(`openssl@3`, `lz4`, `lzo`, `pkcs11-helper`)와 `python@3.14`는 남아요. 정리 방법은 [Homebrew](homebrew.md#uninstall)를 봐요.

로컬 tap까지 제거하려면:

```bash
brew untap seunghwanly/awsvpnctl
```

## Remove Local Data

주의: `.ovpn` profile도 삭제돼요.

Homebrew 설치:

```bash
rm -rf "$(brew --prefix)/etc/awsvpnctl"
rm -rf "$(brew --prefix)/var/log/awsvpnctl"
rm -rf "$(brew --prefix)/var/run/awsvpnctl"
```

source checkout (checkout 디렉터리에서 실행):

```bash
rm -rf etc/profiles/*.ovpn
rm -f etc/config.json
rm -rf log/*
rm -rf var/run/*
```

디렉터리 placeholder를 유지하려면 `.gitkeep`은 지우지 않아도 돼요.
