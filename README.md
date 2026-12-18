# timekeeper

일정 텍스트를 시간순으로 정리하고, 겹침과 빈 시간을 짚어 주는 Claude Code 일정 비서 플러그인입니다. 외부 캘린더 연동이 없어서 API 키가 필요 없습니다.

## 설치

```
/plugin marketplace add ziieun978/timekeeper
/plugin install timekeeper@timekeeper
```

## 사용

```
/timekeeper:plan-day
10:00-11:00 회의
10:30-12:00 공부
14:00 운동
```

겹치는 일정을 맨 위에서 경고하고, 시간표와 미룰 일정 하나를 제안합니다. `schedule.md` 같은 파일 경로를 줘도 됩니다.

## 라이선스

MIT
