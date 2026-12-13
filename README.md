# awsvpnctl

macOS에서 AWS Client VPN(SAML SSO)을 CLI로 연결하고, 끊기면 자동으로 다시 연결해 주는 도구예요.

공식 AWS VPN Client.app을 쓰지 않아요. SAML 패치를 적용한 OpenVPN(`openvpn-aws`)을 직접 실행해요. LaunchAgent 데몬이 AWS SSO 로그인과 VPN 상태를 지켜보다가 자동 연결 대상 프로필을 연결해요. VPN이 연결돼 있는 동안에는 idle sleep을 막아서 화면이 잠겨도 연결이 유지돼요.

Hammerspoon을 쓴다면 메뉴바에서 연결 상태를 보고 connect/disconnect할 수 있어요. 메뉴바는 `awsvpnctl status --json`과 같은 정보를 읽어요.

## Quick Start

처음이라면 Homebrew로 설치해요.

```bash
aws sso login --sso-session <name>
brew tap seunghwanly/awsvpnctl https://github.com/seunghwanly/awsvpnctl.git
brew install awsvpnctl
awsvpnctl setup
awsvpnctl doctor
awsvpnctl connect <profile_name>
awsvpnctl status
```

`<name>`은 `~/.aws/config`의 `[sso-session ...]` 블록 이름이에요. `<profile_name>`은 `setup`에서 가져온 `.ovpn` 파일 이름이에요. `dev.ovpn`을 가져왔다면 `awsvpnctl connect dev`를 써요.

`awsvpnctl setup`은 OpenVPN이 없으면 설치하고, 제한된 sudoers와 LaunchAgent를 설치한 뒤 `~/Downloads`와 `~/Desktop`에서 AWS Client VPN export로 보이는 `.ovpn` 파일을 찾아 프로필 디렉터리로 가져와요. 자동 연결할 프로필도 이때 정해요. 프로필 디렉터리는 Homebrew 설치에서는 `$(brew --prefix)/etc/awsvpnctl/profiles`, source checkout에서는 `etc/profiles/`예요.

파일 후보만 확인하고 가져오지 않으려면 `awsvpnctl setup --skip-import`를 써요.

## Dependencies

### Homebrew가 설치하는 것

`brew install awsvpnctl` 한 번으로 아래 패키지가 함께 설치돼요.

| 패키지 | 용도 | 구분 |
|---|---|---|
| `python@3.14` | formula가 요구하는 Python이에요. CLI는 shebang(`/usr/bin/env python3`)을 따라 `PATH`에서 먼저 잡히는 `python3`로 실행돼요. 표준 라이브러리만 써서 pip 패키지는 필요 없어요. | 런타임 |
| `openvpn-aws` | AWS SAML 인증(`auth-federate`) 패치를 적용한 OpenVPN 2.6.12. 이 tap의 formula예요. | 런타임 |
| `openssl@3`, `lz4`, `lzo`, `pkcs11-helper` | `openvpn-aws`가 링크하는 라이브러리 | 런타임 |
| `docutils`, `pkg-config` | `openvpn-aws`를 빌드할 때만 써요. | 빌드 |

`openvpn-aws`는 미리 빌드된 bottle이 없어서 설치할 때 소스에서 빌드해요. 이때 OpenVPN 소스(`swupdate.openvpn.org`)와 SAML 패치([aws-vpn-client/aws-vpn-client](https://github.com/aws-vpn-client/aws-vpn-client))를 내려받아요. `python@3.14`가 요구하는 나머지 라이브러리도 Homebrew가 알아서 설치해요.

### 직접 준비하는 것

| 항목 | 용도 | 필요한 경우 |
|---|---|---|
| macOS | LaunchAgent, `utun`, `caffeinate` 같은 macOS 기능을 써요. Apple Silicon(`/opt/homebrew`)과 Intel(`/usr/local`) Homebrew 경로를 모두 인식해요. | 항상 |
| Homebrew | 설치와 `openvpn-aws` 빌드. 빌드에는 Xcode Command Line Tools가 필요해요. | 항상 |
| AWS Client VPN `.ovpn` 프로필 | `auth-federate`가 들어 있는 SAML용 설정 파일이에요. VPN 관리자나 셀프서비스 포털에서 받아요. | 항상 |
| 관리자 권한 | `setup`이 `/etc/sudoers.d/aws-vpn-connector`를 설치할 때 한 번 암호를 입력해요. | 항상 |
| 웹 브라우저 | SAML 로그인에 써요. 응답은 `127.0.0.1:35001`에서 받아요. | 항상 |
| AWS CLI v2 | `aws sso login`으로 SSO token을 발급해요. 데몬은 이 token이 유효할 때만 자동 연결해요. | 자동 연결을 쓸 때 |
| Hammerspoon | 메뉴바 상태 표시와 connect/disconnect 액션 | 선택 |

### 필요 없는 것

- **AWS VPN Client.app**: 설치하거나 실행할 필요가 없어요. 이미 설치돼 있어도 awsvpnctl은 이 앱을 쓰지 않아요.
- **pip 패키지**: CLI는 Python 표준 라이브러리만 써요.
- **그 밖의 도구**: `launchctl`, `sudo`, `ifconfig`, `route`, `caffeinate`, `osascript`는 macOS에 기본으로 들어 있어요.

## Basic Usage

```bash
awsvpnctl list
awsvpnctl connect <profile_name>
awsvpnctl status
awsvpnctl disconnect <profile_name>
awsvpnctl remove <profile_name>
awsvpnctl logs <profile_name> -f
awsvpnctl daemon stop
awsvpnctl daemon restart
awsvpnctl exit
```

자동 연결은 AWS SSO에 로그인하면 시작돼요.

```bash
aws sso login --sso-session <name>
```

쓸 수 있는 SSO session 이름은 이렇게 확인해요.

```bash
grep '^\[sso-session' ~/.aws/config
```

데몬을 멈추는 명령은 두 가지예요.

| 명령 | 데몬 | 연결된 VPN | 쓰는 경우 |
|---|---|---|---|
| `awsvpnctl daemon stop` | 중지 | 유지 | 자동 재연결만 잠시 멈출 때 |
| `awsvpnctl exit` | 중지 | 모두 해제 | awsvpnctl을 아예 종료할 때 |

둘 다 `awsvpnctl daemon restart`를 실행하기 전까지 꺼진 상태로 남아요. 재부팅해도 자동으로 다시 켜지지 않아요.

## Development Checkout

소스 코드를 직접 고치거나 기여할 때만 git checkout으로 설치해요.

```bash
git clone git@github.com:seunghwanly/awsvpnctl.git ~/dev/awsvpnctl
cd ~/dev/awsvpnctl
./bin/awsvpnctl setup
./bin/awsvpnctl doctor
```

checkout에서는 `PATH`의 `python3`로 CLI를 실행하고, `openvpn-aws`는 `setup`이 Homebrew로 빌드해요.

checkout 위치는 `~/dev/awsvpnctl`처럼 `~/Documents`, `~/Desktop`, `~/Downloads` 밖을 권장해요. macOS는 이 세 폴더에 대한 background process 접근을 더 엄격하게 막아요.

## Documentation

설치, 설정, 보안 모델, 트러블슈팅은 GitBook 구조로 정리한 [docs/](docs/README.md)에 있어요.

- [Installation](docs/install.md)
- [Homebrew](docs/homebrew.md)
- [Initial Setup](docs/setup.md)
- [Profiles](docs/profiles.md)
- [Usage](docs/usage.md)
- [Auto Reconnect](docs/auto-reconnect.md)
- [Troubleshooting](docs/troubleshooting.md)

## Repository Layout

```text
awsvpnctl/
├── bin/                         # CLI and restricted sudo runner
├── docs/                        # GitBook documentation
├── etc/                         # local config example and profiles directory
├── Formula/                     # Homebrew tap formulae
├── hammerspoon/                 # menu bar integration
├── share/                       # LaunchAgent and sudoers templates
├── var/run/                     # local runtime state, ignored by git
└── log/                         # local logs, ignored by git
```

## Safety

VPN 프로필(`.ovpn`), 생성된 runtime 설정, 로그, `etc/config.json`은 git이 무시해요. `.ovpn`에는 endpoint와 인증서 정보가 들어 있으니 커밋하지 않아요.
