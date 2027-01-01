# RecipeSkillLevels

World of Warcraft **Forever**용 애드온입니다. 전문기술 창 레시피 목록의 각 줄 오른쪽에 숙련도 단계(주황/노랑/초록/회색)를 표시합니다.

- 지원 버전: WoW Forever 1.60.1 (Interface 16001)
- 설정 없음. 설치만 하면 동작합니다.

## 설치

`RecipeSkillLevels` 폴더를 `World of Warcraft\_forever_\Interface\AddOns\` 아래에 넣고 게임을 시작합니다.

## 동작

- `1 15 35 55`처럼 각 숫자를 해당 색으로 표시합니다. 숙련도가 그 값에 이르면 레시피가 그 색이 됩니다.
- 숙련도가 더 오르지 않는 회색 레시피에는 표시하지 않습니다.
- 주황이 시작되는 숙련도를 알 수 없는 레시피는 첫 숫자를 `?`로 표시합니다.
- 데이터에 없는 레시피는 게임이 알려 주는 회색 숙련도만 표시합니다.
- 숫자와 겹치지 않도록 레시피 이름 너비를 줄입니다. 잘린 이름은 마우스를 올리면 전체가 보입니다.

## 동작 방식

- 주황·노랑·초록 숙련도는 게임 API로 얻을 수 없어서 `Data.lua` 표에서 읽습니다.
- 회색 숙련도(`maxTrivialLevel`)와 현재 난이도(`relativeDifficulty`)는 게임 API 값을 씁니다.
- 레시피 목록 줄이 그려질 때 Blizzard 스크롤 목록 콜백(`ScrollUtil.AddInitializedFrameCallback`)으로만 실행됩니다. 매 프레임 갱신이나 이벤트 감시는 없습니다.

## 데이터 갱신

`Data.lua`는 [LibProfessionDB](https://www.curseforge.com/wow/addons/libprofessiondb)의 WoW Forever 데이터(Forever 클라이언트 DBC에서 추출)로 만든 자동 생성 파일입니다. 새 버전이 나오면 아래 명령으로 다시 만듭니다. Windows PowerShell 5.1만 있으면 되고 다른 도구는 필요 없습니다.

```
powershell -ExecutionPolicy Bypass -File Update-Data.ps1
```

- 이미 최신이면 아무것도 바꾸지 않습니다. 같은 버전으로 다시 만들려면 `-Force`를 붙입니다.
- 내려받은 파일은 `_work/`에 저장됩니다(git에서 무시).
- 끝나면 추가·삭제·값이 바뀐 레시피 수를 출력합니다. 게임에서 `/reload` 하면 반영됩니다.

## 라이선스

GPL v3. 숙련도 데이터가 GPL v3인 LibProfessionDB(작성자 Pimptasty)에서 나왔으므로 같은 라이선스를 따릅니다.
