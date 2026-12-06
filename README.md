# FM27 Retire Revive

**English** | [한국어](#한국어)

A BepInEx plugin for Football Manager 27 (macOS, Apple Silicon) that automatically revives retired real players as 15–16-year-old prospects.

## What it does

When a real player retires during your save, the plugin turns him into a 15–16-year-old prospect and sends him to a club of his nationality.

- Positions and abilities are based on the retired player (starting CA 60–85).
- Potential: if the retired player's PA was 150 or lower, the new PA is rolled between 120 and 150; if it was 151 or higher, it is kept within ±20 of the original.
- Face photos carry over for the 2D face pack (for players that have a photo).
- If a retired player becomes a staff member right after retiring, all of his staff attributes are set to 1.
- Revivals are tracked per save, so the same player is not revived twice.

## Requirements

- FM27 on an Apple Silicon Mac with BepInEx 6 (IL2CPP, macOS arm64). BepInEx is **not** included.
- The game language must be **Korean** (the plugin reads today's date from the on-screen date text).

## Install

1. Download `FM27-Retire-Revive-x.y.z.zip` from [Releases](../../releases/latest) and unzip it.
2. Copy `BepInEx/plugins/FM27REVIVE.dll` into your game's `BepInEx/plugins` folder.
3. It is **off by default**. To turn it on, copy `ENABLE/auto_revive_on.txt` into your game's `BepInEx` folder (the folder that contains `plugins`, not inside it). Delete that file to turn it off.
4. Change this only while the game is closed. It takes effect on the next launch.
5. To uninstall, delete the DLL.

## Read before using

- **Back up your saves first.** The plugin changes game data directly and it cannot be undone in game.
- When a player is revived, one existing 15–16-year-old prospect at that club is replaced by the retired player.
- Single-player only. Do not use it with online features.
- This is an unofficial plugin. Use it at your own risk; the author is not responsible for save corruption or crashes.
- Verified on the **Epic Games** build `27.1.1.2511875` only. On other Epic builds the plugin does not start, for safety.
- **Steam (macOS) is untested.** The Steam build's game files differ from the one tested. On Steam the plugin only works once you create `auto_revive_on.txt`, and before writing anything it checks a sample of player records. If the check fails, or if three revivals in a row fail, it stops writing for that save and logs the reason. Please back up your saves anyway.
- After a game update, turn the plugin off and wait for a new version to be confirmed.
- Some retired players without name data are skipped.

## Automatic updates

About 30 seconds after the game starts, the plugin checks this repository's latest release. If there is a newer version, it downloads it and replaces the plugin file; the new file is used from the next launch, and the old one is kept as `FM27REVIVE.dll.bak`.

- The update is applied only if the developer's signature is valid, the file hash matches the signed value, and your current game version is listed as verified for that release (Steam installs receive releases marked for Steam).
- Nothing personal is sent; it only downloads two files.
- To turn it off, create an empty file named `no_auto_update.txt` in the `BepInEx` folder.

## Logs and reporting problems

- `BepInEx/auto_revive_log.txt` – what the plugin did
- `BepInEx/auto_revive_done.txt` – revived players
- `BepInEx/LogOutput.log` – BepInEx log

If you try it on Steam, please open an issue and tell us whether it worked, with `LogOutput.log` and `auto_revive_log.txt` attached.

---

## 한국어

Football Manager 27(macOS, Apple 실리콘)용 BepInEx 플러그인입니다. 은퇴한 실존 선수를 15~16세 유망주로 자동으로 되살려 같은 국적 구단에 보냅니다.

### 하는 일
- 능력·포지션은 은퇴 선수를 바탕으로 정해집니다 (현재 능력 CA 60~85).
- 잠재 능력: 은퇴 선수의 PA가 150 이하였다면 120~150 사이로 새로 정하고, 151 이상이면 ±20 안에서 정합니다.
- 얼굴 사진도 2D 페이스팩으로 이어집니다 (사진이 있는 선수 기준).
- 은퇴 직후 스탭이 된 선수는 스탭 능력치가 모두 1로 바뀝니다.
- 세이브마다 따로 기록하므로 같은 선수가 두 번 부활하지 않습니다.

### 필요한 것
- Apple 실리콘 Mac의 FM27 + BepInEx 6 (IL2CPP, macOS arm64). BepInEx는 **포함돼 있지 않습니다**.
- 게임 언어는 **한국어**여야 합니다 (화면의 날짜 글자를 읽어 오늘 날짜를 알아냅니다).

### 설치
1. [Releases](../../releases/latest)에서 `FM27-Retire-Revive-x.y.z.zip`을 받아 압축을 풉니다.
2. `BepInEx/plugins/FM27REVIVE.dll`을 게임의 `BepInEx/plugins` 폴더에 넣습니다.
3. 기본은 **꺼져 있습니다**. 켜려면 `ENABLE/auto_revive_on.txt`를 게임의 `BepInEx` 폴더(`plugins` 폴더의 바깥)에 복사합니다. 끄려면 그 파일을 지웁니다.
4. 켜고 끄는 것은 게임을 끈 상태에서 하고, 다시 켜면 적용됩니다.
5. 제거는 DLL을 지우면 됩니다.

### 꼭 읽으세요
- **켜기 전에 세이브를 백업하세요.** 게임 데이터를 직접 바꾸며, 게임 안에서 되돌릴 수 없습니다.
- 부활할 때 그 구단에 있던 15~16세 유망주 한 명의 자리를 은퇴 선수가 대신 차지합니다.
- 싱글 플레이 전용입니다. 온라인 요소가 있는 모드에서는 사용하지 마세요.
- 비공식 플러그인입니다. 세이브 손상이나 게임 멈춤 등 사용으로 생긴 문제에 대해 만든 사람은 책임지지 않습니다.
- **에픽게임즈판** `27.1.1.2511875`에서만 확인했습니다. 다른 에픽 버전에서는 안전을 위해 켜지지 않습니다.
- **스팀(맥)판은 아직 시험 전입니다.** 게임 파일이 달라서, 스팀판에서는 `auto_revive_on.txt`를 만들어야만 일하고 쓰기 전에 선수 기록 모양을 표본으로 점검합니다. 점검에서 어긋나거나 연달아 3번 실패하면 그 세이브에서는 아무것도 쓰지 않고 로그에 이유를 남깁니다. 그래도 반드시 백업 후 사용하세요.
- 게임이 업데이트되면 플러그인을 끄고 새 버전 확인을 기다리세요.
- 이름 정보가 없는 일부 은퇴 선수는 건너뜁니다.

### 자동 업데이트
게임을 켠 뒤 약 30초 뒤에 이 저장소의 최신 릴리스를 확인하고, 새 버전이 있으면 받아서 플러그인 파일을 바꿉니다. 바뀐 파일은 다음 실행부터 쓰이고, 이전 파일은 `FM27REVIVE.dll.bak`으로 남습니다.
- 개발자의 서명이 맞고, 파일 해시가 같고, 지금 게임 버전이 그 릴리스에서 확인된 버전일 때만 바꿉니다(스팀판은 스팀 대상으로 올린 릴리스면 받습니다).
- 보내는 개인 정보는 없고 파일 두 개를 받기만 합니다.
- 끄려면 `BepInEx` 폴더에 `no_auto_update.txt` 빈 파일을 만드세요.

### 기록과 문제 신고
- `BepInEx/auto_revive_log.txt` – 처리 기록
- `BepInEx/auto_revive_done.txt` – 부활한 선수 목록
- `BepInEx/LogOutput.log` – BepInEx 로그

스팀판에서 시험해 보셨다면 잘 됨/안 됨과 함께 `LogOutput.log`, `auto_revive_log.txt`를 첨부해 이슈로 알려 주세요.
