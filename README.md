# Worklog

`아이디어 시안 · Idea prototype`

업무를 일상·프로젝트·자율 업무로 나눠 기록하면 주간 보고서를 만들어 줍니다.

Log work as routine, project or self-directed tasks, and get a weekly report built from it.

- **만든 도구 · Built with:** Single HTML file
- **다른 시안 · More prototypes:** [zerosong0613-design](https://github.com/zerosong0613-design)

## 왜 만들었나 · Why

그날 한 일을 여기저기 메모로 남기면 주간 보고를 쓸 때 다시 찾아 정리해야 합니다. 매일 짧게 기록해 두고, 한 주가 끝나면 그 기록으로 보고서를 바로 만들려고 만들었습니다.

Daily work ends up in scattered notes, so writing the weekly report means digging it all up again. This keeps short daily entries and turns them into a weekly report at the end of the week.

## 화면 · Screens

- **업무 기록:** 분류(루틴·프로젝트·자율)와 항목을 고르고 내용·상태·날짜를 적어 저장하며, 옆 목록을 분류별로 봅니다 · Pick a category and item, write what you did with a status and date, and filter the list beside it.
- **항목 관리:** 분류와 분류별 업무 항목을 추가·수정·삭제하고, 끝난 항목은 종결로 표시해 입력 목록에서 숨깁니다 · Add, rename or remove categories and work items, and mark finished items as closed to hide them from the input list.
- **주간보고:** 주를 앞뒤로 넘기며 그 주 기록을 분류·항목별로 묶은 보고서를 보고 복사합니다 · Step through weeks and copy a report that groups that week's entries by category and item.
- **백업 / 통계:** JSON 파일 내보내기·불러오기, 클라우드 동기화와 AI 키 설정, 통계 요약과 최근 기록 추이를 봅니다 · Export or import a JSON file, set up cloud sync and the AI key, and see summary stats and recent trends.

## 써 보는 순서 · How it works

1. 항목 관리에서 내 업무에 맞게 분류와 항목을 정리합니다 · Set up categories and items to match your work in 항목 관리.
2. 업무 기록에서 그날 한 일을 짧게 적고 상태를 골라 저장합니다. 필요하면 AI 다듬기로 문장을 정리합니다 · Log what you did each day with a status, and tidy the wording with AI 다듬기 if you like.
3. 주간보고에서 주를 고르고 복사 버튼으로 보고서를 가져갑니다 · Pick the week in 주간보고 and copy the report.

## 시안 범위 · Prototype scope

- **되는 것 · Works:** 기록과 항목은 브라우저 localStorage에 저장되고, 주간 보고서는 기록으로 바로 만들어지며, JSON 내보내기·불러오기가 됩니다. AI 다듬기(Anthropic API 키 필요)와 jsonbin.io 동기화(Secret Key 필요)도 연결돼 있습니다 · Entries and items are saved in browser localStorage, the weekly report is built from them directly, and JSON export and import work. AI 다듬기 (needs an Anthropic API key) and jsonbin.io sync (needs a Secret Key) are also wired up.
- **예시·미완성 · Sample or not built:** 처음 열면 예시 업무 항목만 있고 기록은 비어 있습니다. 로그인과 서버가 없어 기기마다 따로 저장되며, 주간보고는 기본 세 분류만 처리해 분류를 새로 만들거나 이름을 바꾸면 보고서가 나오지 않습니다 · On first open only sample work items are loaded and there are no entries. With no login or server each device keeps its own data, and 주간보고 only handles the three default categories, so adding or renaming a category stops the report from showing.
