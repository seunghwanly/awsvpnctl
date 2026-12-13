# Homebrew

awsvpnctl은 Homebrew tap으로 설치해요.

## Install

현재 repository 이름이 `homebrew-awsvpnctl`이 아니므로 tap을 추가할 때 URL을 명시해요.

```bash
brew tap seunghwanly/awsvpnctl https://github.com/seunghwanly/awsvpnctl.git
brew install awsvpnctl
awsvpnctl setup
awsvpnctl doctor
```

`brew install`은 파일을 Cellar에 설치해요. macOS 권한이 필요한 OpenVPN, sudoers, LaunchAgent 구성은 사용자가 직접 실행한 `awsvpnctl setup`에서 설명과 확인 후 처리해요.

## Dependencies

`brew install awsvpnctl`은 아래 패키지를 함께 설치해요.

| 패키지 | 용도 | 구분 |
|---|---|---|
| `python@3.14` | formula가 요구하는 Python이에요. CLI는 shebang(`/usr/bin/env python3`)을 따라 `PATH`에서 먼저 잡히는 `python3`로 실행돼요. 표준 라이브러리만 써서 pip 패키지는 필요 없어요. | 런타임 |
| `openvpn-aws` | AWS SAML 인증(`auth-federate`) 패치를 적용한 OpenVPN 2.6.12. 이 tap의 formula예요. | 런타임 |
| `openssl@3`, `lz4`, `lzo`, `pkcs11-helper` | `openvpn-aws`가 링크하는 라이브러리 | 런타임 |
| `docutils`, `pkg-config` | `openvpn-aws`를 빌드할 때만 써요. | 빌드 |

`openvpn-aws`는 bottle이 없어서 설치할 때 소스에서 빌드해요. 이때 OpenVPN 소스(`swupdate.openvpn.org`)와 SAML 패치([aws-vpn-client/aws-vpn-client](https://github.com/aws-vpn-client/aws-vpn-client))를 내려받아요. 패치 저장소는 예전 `samm-git/aws-vpn-client`에서 이전된 곳이에요.

`python@3.14`가 요구하는 나머지 라이브러리도 Homebrew가 알아서 설치해요.

## Installed Layout

Homebrew 설치에서는 코드와 사용자 데이터가 분리돼요.

```text
Code:     $(brew --prefix)/opt/awsvpnctl/libexec
Profiles: $(brew --prefix)/etc/awsvpnctl/profiles
Config:   $(brew --prefix)/etc/awsvpnctl/config.json
Logs:     $(brew --prefix)/var/log/awsvpnctl
State:    $(brew --prefix)/var/run/awsvpnctl
```

이렇게 해야 `brew upgrade awsvpnctl`을 해도 profile과 로그가 Cellar version directory에 묶이지 않아요.

## Upgrade

```bash
brew update
brew upgrade awsvpnctl
awsvpnctl setup --skip-import
awsvpnctl doctor
```

upgrade 후 `setup --skip-import`를 다시 실행하는 이유는 LaunchAgent와 sudoers가 현재 `opt` 경로를 가리키는지 확인하기 위해서예요. Hammerspoon 메뉴바를 연결해 둔 경우 끊기거나 오래된 링크도 이때 다시 연결해요.

실행 중인 데몬은 upgrade 전 코드로 돌고 있어요. 새 코드를 쓰려면 데몬을 재시작해요.

```bash
awsvpnctl daemon restart
```

## Uninstall

```bash
awsvpnctl uninstall
brew uninstall awsvpnctl
```

OpenVPN dependency까지 제거하려면:

```bash
brew uninstall openvpn-aws
```

함께 설치된 라이브러리(`openssl@3`, `lz4`, `lzo`, `pkcs11-helper`)와 `python@3.14`는 남아요. 다른 formula가 쓰지 않는 것만 정리하려면 `brew autoremove`를 써요. 이 명령은 awsvpnctl과 무관한 미사용 dependency도 같이 지우니 목록을 확인하고 진행해요.

tap 제거:

```bash
brew untap seunghwanly/awsvpnctl
```

## Standard Tap Shortcut

다음처럼 URL 없는 짧은 명령을 쓰려면 GitHub repository 이름이 `homebrew-awsvpnctl`이어야 해요.

```bash
brew tap seunghwanly/awsvpnctl
brew install awsvpnctl
```

현재 repository를 그대로 쓰는 동안은 URL을 붙인 tap 명령을 사용해요.
