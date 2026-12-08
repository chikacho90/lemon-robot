# 레몬 로봇 (Lemon Robot)

<!--sec:readme-intro-->
레몬 로봇은 [Lemon Desk](https://lemondesk.interaction.hnine.com) 과수원과 직군 띠를 대신 돌봐 주는 Mac·Windows 도우미예요. 팔기·사기·가판대·조합 납품·업그레이드를 모두 코인으로 계산해서 가장 이득인 쪽으로 해요. 과수원 창고는 <!--fact:every_default-->10<!--/fact-->분마다 팔고, 팔 때마다 본전을 가장 빨리 뽑는 업그레이드(바꿔 심기, 땅 넓히기, 해금, 일꾼, 가판대)를 사요. 직군이 목장이면 시세를 보고 팔고, 조합 코인으로 동물·창고·일꾼을 사고, 더 버는 동물로 칸을 바꿔요(밭·바다 직군은 차례로 붙이는 중). 가판대 병 만들기, 손님 주문·조합 납품 채우기, 잡초 뽑기, 선물 묘목 심기, 이웃 물 주기·선물도 해요. 화면 아래 띠 왼쪽 끝에 작은 로봇이 서 있고, 마우스를 올리면 과수원과 직군 띠의 할 일·오늘 번 돈·최근 한 일을 보여 줘요. 띠 위에는 흰 말·고양이·다람쥐·토끼 펫도 돌아다녀요(로봇 메뉴 펫에서 켜고 끔).

Lemon Desk 팀이 만든 앱이 아니에요. 개인이 만든 도구라서 게임이 바뀌면 잠깐 멈출 수 있어요(그땐 사기만 멈추고 팔기는 계속해요). 고쳐지면 저절로 업데이트돼요.
<!--/sec:readme-intro-->

## 준비

<!--sec:readme-ready-->
- Mac: macOS <!--fact:macos_min-->13<!--/fact--> 이상, Lemon Desk 2.0 이상 · Windows: 10·11, Lemon Desk for Windows 2.2 이상
- Lemon Desk 설정에서 **AI 연결**을 켜 두기. Claude 같은 AI 도구는 없어도 되고, 그 옆 [연결]도 누를 필요 없어요. 레몬 로봇이 이 연결로 팔고 사요.
  - App Store에서 받은 Lemon Desk에는 AI 연결이 없어요. 그때는 **폰으로 보기**를 켜고, 처음에 뜨는 '다른 앱의 데이터에 접근' 창에서 **허용**을 눌러요.
- 컴퓨터가 잠들면 못 해요(화면만 꺼진 건 괜찮아요).
<!--/sec:readme-ready-->

## 설치 (둘 중 하나)

<!--sec:readme-install-->
**A. DMG (추천)**

[LemonRobot.dmg](https://github.com/chikacho90/lemon-robot/releases/latest/download/LemonRobot.dmg)를 열고 `Lemon Robot`을 응용 프로그램 폴더로 끌어 놓은 뒤 열어요. 애플 공증을 받은 앱이라 경고 창 없이 열려요.

**B. 터미널 한 줄**

```
curl -fsSL https://github.com/chikacho90/lemon-robot/releases/latest/download/install.sh | bash
```

Windows는 [소개 페이지](https://lemonrobot.interaction.hnine.com/#windows)의 설치 파일이나 PowerShell 한 줄로 깔아요.
<!--/sec:readme-install-->

## 처음 켜면

<!--sec:readme-first-->
- 허용 창은 뜨지 않아요. AI 연결로 게임에 직접 붙어요(App Store 판 게임만 예외, 위 준비 참고).
- "배경 항목이 추가됨" 알림이 한 번 떠요. 다음 로그인부터 저절로 켜진다는 뜻이에요.
- 그 밖의 권한(손쉬운 사용, 화면 기록 등)은 필요 없어요.
<!--/sec:readme-first-->

## 업데이트

<!--sec:readme-update-->
알아서 돼요. 팔고 살 때마다(기본 <!--fact:every_default-->10<!--/fact-->분) 새 버전을 확인하고 바로 받아요. 앱째로 바꾼 뒤 몇 초 다시 켜져요. 맥·윈도우 앱 모두 버전 번호는 하나예요(메뉴 > 버전). 서명을 확인한 것만 받아요. 바로 확인하려면 로봇 누르기 > **업데이트 확인**.
<!--/sec:readme-update-->

## 쓰는 법

<!--sec:readme-use-->
- 로봇에 마우스 올리기: 과수원과 직군 띠의 할 일·오늘·이번 주 기록 보기
- 로봇 누르기(오른쪽 클릭도 같음): 메뉴. 과수원 관리 창 열기, 띠에 보이기(관리 창 없이 과수원·목장 바꾸기), 한 시간 쉬기, 설정, 펫, 피드백 남기기, 버전, 업데이트 확인, 업데이트 내역(이 사이트의 [업데이트 내역](https://lemonrobot.interaction.hnine.com/changes/) 열기), 끝내기
- 설정: 팔기·사기·업데이트 간격(<!--fact:every_min-->1<!--/fact-->~<!--fact:every_max-->30<!--/fact-->분, 기본 <!--fact:every_default-->10<!--/fact-->분), 업그레이드 알아서 사기, 자동 서리 보내기(기본 <!--fact:raid_default-->꺼짐<!--/fact-->), 이웃 물 주기·선물, 게임이 꺼지면 다시 켜기, 자랑 알아서 올리기, 새 버전 알아서 받기, 로그인할 때 켜기, 기록 폴더 열기
<!--/sec:readme-use-->

## 키와 개인정보

<!--sec:readme-keys-->
- 게임에는 Lemon Desk의 AI 연결로 붙어요. 폰으로 보기를 쓸 때 폰 연결 키는 Lemon Desk 서버(`lemondesk-api.interaction.hnine.com`)에 폰 화면과 같은 방식으로 보낼 때만 써요. 다른 곳으로 보내지 않고 기록에 남기지 않아요. 서리를 켜면 과수원 키도 같은 방식으로 써요.
- 업데이트 확인은 GitHub(`github.com/chikacho90/lemon-robot`)에서 받기만 해요. 아무것도 보내지 않아요.
- 판매 기록과 계획은 이 컴퓨터에만 있어요: `~/Library/Application Support/Lemon Robot/`, `~/Library/Logs/Lemon Robot/`
<!--/sec:readme-keys-->

## 지우기

<!--sec:readme-remove-->
1. 로봇 누르기 > **끝내기**
2. 앱을 휴지통에 버리고, 위 두 폴더와 키체인 접근의 `lemon-robot` 항목을 지워요.
3. 게임 설정에서 AI 연결을 끄면 로봇이 바로 게임을 못 움직여요.
<!--/sec:readme-remove-->

## 안 될 때

로봇 창 맨 위에 할 일이 떠요(AI 연결 켜기 등). 자세한 건 로봇 누르기 > 설정 > 기록 폴더 열기 > `lemon-robot.log`.
