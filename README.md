**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 나는 어디에 있는가? — 좌표계로 본 매핑 (좌표 첫걸음)

연구실이 그동안 만든 공간·벡터·지도·데이터 콘텐츠에서 **기본이 되는 좌표계만** 골라, 처음 오신 분이 차례로 따라올 수 있게 다시 쓴 강의형 안내서입니다. 자매편 **「최적화 첫걸음」**이 "어디로 가야 하나?"를 묻는다면, 이 시리즈는 그 앞의 질문 "나는 어디에 있는가?"를 맡습니다.

박사가 강의하고, 조교 하루·초파리 연구원·주판봇이 돕고, 수강생 시아·모아·X1·X2·X3가 듣는 강의실 형식입니다. 연구실 비전공자판 스킬(ai-lab-explainer-plain v1.3, 흰 배경 "낮의 연구실")을 따릅니다.

- 사이트: https://adminmrobo.github.io/hello_space_lab/
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 장 | 파일 | 내용 | 부록 게임·시연 |
|---|---|---|---|
| 목차 | `index.html` | 강의 계획표, 강의실 사람들, 자매편 안내, 다시 쓴 연구실 콘텐츠 | — |
| 1장 수직선 | `01_number_line.html` | 기준점·방향·눈금, 0층 없는 엘리베이터, 섭씨·화씨, 표준화 자 | 자 통역사 (4판) |
| 2장 좌표평면 | `02_plane.html` | 좌석표 순서쌍, 직선 거리 5와 골목 거리 7, 점과 화살표 | 거리만 알려 주는 보물찾기 · GPS (4판) |
| 3장 극좌표 | `03_polar.html` | (3, 4) = (5, 53.1°), 피자 테두리, 12월과 1월 시계판 | 레이더 관제실 (4판) |
| 4장 공간좌표 | `04_space.html` | 그림자 + 높이, (2, 3, 6) → 7, 모눈·원통·지구본 자 | 드론 배송 (4판) |
| 5장 지구와 지도 | `05_earth_map.html` | 위도·경도, 경도 1도 = 111.2 km × cos(위도), 메르카토르와 매핑의 대가 | 지구 배송센터 (4판) |
| 6장 데이터의 좌표 | `06_data_space.html` | 특성 공간, 표준화 후 거리, n차원, 좌표 위의 오차 지형 → 최적화 첫걸음 | 쿠폰 담당자 · 가장 가까운 이웃 (4판) |
| 마지막 장 | `practice/index.html` | 실전 연습장: 지구 배송센터·관제탑·물류창고·추천 매장 (주소 끝 `#ship` `#radar` `#ware` `#shop`) | 미션 12개 |

모든 페이지는 흰 배경의 단일 HTML 파일입니다(외부 요청은 글꼴 하나). 그래프와 3D는 Canvas로 직접 그렸고, 3D는 끌거나 시점 버튼·화살표 키로 돌릴 수 있습니다. 페이지 끝에 지식 색인(`#kg`)과 온톨로지·서지 꾸러미(`#export`)가 있습니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 다시 쓴 연구실 콘텐츠

| 콘텐츠 | 쓴 곳 |
|---|---|
| [자와 각도기의 방](https://adminmrobo.github.io/euclidean_space_lab/) | 모눈·자·각도기·화살표 (1·2·4장) |
| [벡터 분석 랩](https://adminmrobo.github.io/vector_analysis_lab/) | 네 가지 자, 피자, 12월과 1월, 경도 1도, 그린란드 (3·4·5장) |
| [좌표축 위의 그릇 · 최적화 첫걸음](https://adminmrobo.github.io/optimization_3d_map/) | 3D 지형, 오차를 높이로 (4·6장), 빌드·그림 모듈 |
| [머신러닝 모델 도감](https://adminmrobo.github.io/machine_learning_model_atlas/) | 같은 모눈 위의 데이터 (6장) |
| [벡터 DB 연구실](https://adminmrobo.github.io/vector_db_lab/) · [텐서 연구실](https://adminmrobo.github.io/what_is_tensor/) | 임베딩과 고차원 점 (6장) |
| [우연의 과학통계학](https://adminmrobo.github.io/statistics_note/) | 표준화 점수 (1·6장) |

## 폴더

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

다시 만들기: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
검사: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 그림

16비트 RPG 픽셀아트 표지 8장(`img/cover_*.webp`, 480×270 격자를 NEAREST 4배로 키운 1920×1080 무손실 WebP)이 들어 있습니다. 지시문은 `docs/IMAGE_PROMPTS.md`.

## 저작권

캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다. 숫자·고객·도시 예시는 설명용이며 경영·투자 권고가 아닙니다.

---

<a id="en"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, the December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="zh"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="ja"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="uz"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat fermasi | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To'rtta chizg'ich, pitsa, dekabr va yanvar, 1 gradus meridian, Grenlandiya (3–5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота в 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="vi"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="en"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, the December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="zh"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="ja"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="uz"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat fermasi | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To'rtta chizg'ich, pitsa, dekabr va yanvar, 1 gradus meridian, Grenlandiya (3–5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота в 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="vi"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="en"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, the December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="zh"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="ja"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="uz"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat fermasi | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To'rtta chizg'ich, pitsa, dekabr va yanvar, 1 gradus meridian, Grenlandiya (3–5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота в 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="vi"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="en"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, the December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="zh"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="ja"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="uz"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat fermasi | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To'rtta chizg'ich, pitsa, dekabr va yanvar, 1 gradus meridian, Grenlandiya (3–5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота в 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="vi"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat sirtmog‘i | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To‘rt o‘lchov, pitsa, dekabr va yanvar, 1 daraja uzunlik, Grenlandiya (3- va 5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="en"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, the December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="zh"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="ja"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="uz"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat fermasi | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To'rtta chizg'ich, pitsa, dekabr va yanvar, 1 gradus meridian, Grenlandiya (3–5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота в 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="vi"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="en"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, the December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="zh"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="ja"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="uz"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat fermasi | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To'rtta chizg'ich, pitsa, dekabr va yanvar, 1 gradus meridian, Grenlandiya (3–5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота в 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="vi"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.

---

<a id="en"></a>

# Where am I? — Mapping through coordinate systems (First Steps in Coordinates)

This is a lecture-style guide that picks out **only the basic coordinate systems** from the spatial, vector, map, and data content the lab has built so far, rewritten so that newcomers can follow along step by step. If the sister series **"First Steps in Optimization"** asks "Where should I go?", this series takes on the question that comes before it: "Where am I?"

It is set up as a lecture room: the Doctor teaches, the teaching assistant Haru, the Fruit Fly Researcher, and AbaBot help, and students Sia, Moa, X1, X2, and X3 listen. It follows the skill for non-specialists (ai-lab-explainer-plain v1.3, the "Daytime Lab" on a white background).

- Site: https://adminmrobo.github.io/hello_space_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Chapter | Files | Content | Appendix: Games and demos |
|---|---|---|---|
| Contents | `index.html` | Lecture schedule, people in the lecture room, guide to the sister series, rewritten lab content | — |
| Ch. 1 Number line | `01_number_line.html` | Reference point, direction, and scale; an elevator with no floor 0; Celsius and Fahrenheit; the standardized ruler | Ruler Interpreter (4th ed.) |
| Ch. 2 Coordinate plane | `02_plane.html` | Seat-chart ordered pairs; straight-line distance 5 vs. street distance 7; points and arrows | Treasure hunt that only tells you distance · GPS (4th ed.) |
| Ch. 3 Polar coordinates | `03_polar.html` | (3, 4) = (5, 53.1°), pizza crust, the December and January clock face | Radar control room (4th ed.) |
| Ch. 4 Spatial coordinates | `04_space.html` | Shadow + height; (2, 3, 6) → 7; grid, cylinder, and globe rulers | Drone delivery (4th ed.) |
| Ch. 5 Earth and maps | `05_earth_map.html` | Latitude and longitude; one degree of longitude = 111.2 km × cos(latitude); Mercator and the price of mapping | Earth distribution center (4th ed.) |
| Ch. 6 Coordinates of data | `06_data_space.html` | Feature space; distance after standardization; n dimensions; error landscape over coordinates → First Steps in Optimization | Coupon manager · Nearest neighbors (4th ed.) |
| Final chapter | `practice/index.html` | Practice Lab: Earth distribution center, control tower, warehouse, recommended store (addresses ending in `#ship` `#radar` `#ware` `#shop`) | 12 missions |

Every page is a single HTML file on a white background (one external request, for the font). Graphs and 3D are drawn directly with Canvas; the 3D views can be rotated by dragging or with the view buttons and arrow keys. At the end of each page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. Opening a translated address takes you straight there.
- Add `?lang=en` (or the like) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Rewritten lab content

| Content | Where it was written |
|---|---|
| [Room of Rulers and Protractors](https://adminmrobo.github.io/euclidean_space_lab/) | Grids, rulers, protractors, arrows (Ch. 1, 2, 4) |
| [Vector Analysis Lab](https://adminmrobo.github.io/vector_analysis_lab/) | Four rulers, pizza, December and January, 1 degree of longitude, Greenland (Chapters 3–5) |
| [Bowls on Coordinate Axes · First Steps in Optimization](https://adminmrobo.github.io/optimization_3d_map/) | 3D terrain, error as height (Ch. 4, 6), build and drawing modules |
| [Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) | Data on the same grid (Ch. 6) |
| [Vector DB Lab](https://adminmrobo.github.io/vector_db_lab/) · [Tensor Lab](https://adminmrobo.github.io/what_is_tensor/) | Embeddings and high-dimensional points (Ch. 6) |
| [Science of Chance: Statistics](https://adminmrobo.github.io/statistics_note/) | Standardized scores (Ch. 1, 6) |

## Folder

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Rebuild: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Checks: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Figure

Includes eight 16-bit RPG pixel-art covers (`img/cover_*.webp`; 1920×1080 lossless WebP made by enlarging a 480×270 grid 4× with NEAREST). The prompts are in `docs/IMAGE_PROMPTS.md`.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun. The numbers, customers, and city examples are for explanation only and are not business or investment advice.

---

<a id="zh"></a>

# 我在哪里？——用坐标系看映射（坐标入门）

从实验室至今制作的空间、向量、地图、数据内容中，只挑出**作为基础的坐标系**，为初次到来的人重新写成可以依次跟随的讲义式指南。姊妹篇**《优化入门》**问的是“该往哪里去？”，本系列则负责它之前的问题“我在哪里？”。

是博士授课、助教小晴·小猴子·算盘宝协助、学员西娅·茉雅·X1·X2·X3听课的讲堂形式。遵循非专业版技能（ai-lab-explainer-plain v1.3，白底“白天的实验室”）。

- 网站：https://adminmrobo.github.io/hello_space_lab/index.zh.html
- 作者 · 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | 文件 | 内容 | 附录 游戏·演示 |
|---|---|---|---|
| 目录 | `index.html` | 课程计划表、讲堂人物、姊妹篇介绍、重写的实验室内容 | — |
| 第1章 数轴 | `01_number_line.html` | 基准点·方向·刻度，没有0层的电梯，摄氏与华氏，标准化尺 | 尺翻译官（第4版） |
| 第2章 坐标平面 | `02_plane.html` | 座位表有序数对，直线距离5与小巷距离7，点与箭头 | 只告诉距离的寻宝·GPS（第4版） |
| 第3章 极坐标 | `03_polar.html` | (3, 4) = (5, 53.1°)，披萨边缘，12月与1月的钟面 | 雷达管制室（第4版） |
| 第4章 空间坐标 | `04_space.html` | 影子 + 高度，(2, 3, 6) → 7，方格·圆柱·地球仪尺 | 无人机配送（第4版） |
| 第5章 地球与地图 | `05_earth_map.html` | 纬度·经度，经度1度 = 111.2 km × cos(纬度)，墨卡托与映射的代价 | 地球配送中心（第4版） |
| 第6章 数据的坐标 | `06_data_space.html` | 特征空间，标准化后的距离，n维，坐标上的误差地形 → 优化入门 | 优惠券负责人 · 最近邻（第4版） |
| 最后一章 | `practice/index.html` | 实战练习场：地球配送中心·指挥塔·物流仓库·推荐门店（地址末尾 `#ship` `#radar` `#ware` `#shop`） | 12个任务 |

所有页面都是白底的单一HTML文件（外部请求仅一个字体）。图表与3D用Canvas直接绘制，3D可拖动或用视角按钮、方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩文原版和6种外语版。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 重写的实验室内容

| 内容 | 改写处 |
|---|---|
| [尺子与量角器的房间](https://adminmrobo.github.io/euclidean_space_lab/) | 网格、尺、量角器、箭头（第 1·2·4 章） |
| [向量分析实验室](https://adminmrobo.github.io/vector_analysis_lab/) | 四种尺、比萨、12 月与 1 月、经度 1 度、格陵兰（第 3·4·5 章） |
| [坐标轴上的碗 · 优化入门](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形，误差作为高度（第4·6章），构建·图形模块 |
| [机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同一网格上的数据（第 6 章） |
| [向量数据库实验室](https://adminmrobo.github.io/vector_db_lab/) · [张量实验室](https://adminmrobo.github.io/what_is_tensor/) | 嵌入与高维点（第6章） |
| [偶然的科学统计学](https://adminmrobo.github.io/statistics_note/) | 标准化分数（第 1·6 章） |

## 文件夹

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

重新生成：`python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
检查：`node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 图

包含16位RPG像素画封面8张（`img/cover_*.webp`，将480×270网格以NEAREST放大4倍得到的1920×1080无损WebP）。指令见 `docs/IMAGE_PROMPTS.md`。

## 版权

角色名称·设定·插画未经版权所有者安尚善许可不得使用。数字·客户·城市示例仅供说明，不构成经营或投资建议。

---

<a id="ja"></a>

# 私はどこにいるのか？ — 座標系で見るマッピング（座標はじめの一歩）

研究室がこれまで作ってきた空間・ベクトル・地図・データのコンテンツから、**基本となる座標系だけ**を選び、初めての方が順に付いてこられるように書き直した講義形式の案内書です。姉妹編**「最適化はじめの一歩」**が「どこへ行くべきか？」を問うなら、このシリーズはその前の問い「私はどこにいるのか？」を担当します。

博士が講義し、助手ハル・ショウジョウバエ研究員・アバボットが手伝い、受講生シア・モア・X1・X2・X3が聞く講義室の形式です。非専門家向けのスキル（ai-lab-explainer-plain v1.3、白背景「昼の研究室」）に従っています。

- サイト: https://adminmrobo.github.io/hello_space_lab/index.ja.html
- 文 · 安尚善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 章 | ファイル | 内容 | 付録 ゲーム・デモ |
|---|---|---|---|
| 目次 | `index.html` | 講義計画、講義室の人々、姉妹編の案内、書き直した研究室コンテンツ | — |
| 第1章 数直線 | `01_number_line.html` | 基準点・方向・目盛り、0階のないエレベーター、摂氏・華氏、標準化の定規 | 定規の通訳者（4版） |
| 第2章 座標平面 | `02_plane.html` | 座席表の順序対、直線距離5と路地距離7、点と矢印 | 距離だけ教えるお宝探し · GPS（4版） |
| 第3章 極座標 | `03_polar.html` | (3, 4) = (5, 53.1°)、ピザの縁、12月と1月の時計盤 | レーダー管制室（4版） |
| 第4章 空間座標 | `04_space.html` | 影＋高さ、(2, 3, 6) → 7、方眼・円筒・地球儀の定規 | ドローン配送（4版） |
| 第5章 地球と地図 | `05_earth_map.html` | 緯度・経度、経度1度 = 111.2 km × cos(緯度)、メルカトルとマッピングの代償 | 地球の配送センター（4版） |
| 第6章 データの座標 | `06_data_space.html` | 特徴空間、標準化後の距離、n次元、座標の上の誤差の地形 → 最適化はじめの一歩 | クーポン担当者 · 最近傍（4版） |
| 最終章 | `practice/index.html` | 実践演習場: 地球の配送センター・管制塔・物流倉庫・おすすめ店舗（住所の末尾 `#ship` `#radar` `#ware` `#shop`） | ミッション12個 |

すべてのページは白背景の単一HTMLファイルです（外部リクエストはフォント一つ）。グラフと3DはCanvasで直接描いており、3Dはドラッグまたは視点ボタン・矢印キーで回せます。ページ末尾には知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 書き直した研究室コンテンツ

| コンテンツ | 書いた場所 |
|---|---|
| [定規と分度器の部屋](https://adminmrobo.github.io/euclidean_space_lab/) | 方眼・ものさし・分度器・矢印（1・2・4章） |
| [ベクトル分析ラボ](https://adminmrobo.github.io/vector_analysis_lab/) | 4種類のものさし、ピザ、12月と1月、経度1度、グリーンランド（3・4・5章） |
| [座標軸の上の器 · 最適化はじめの一歩](https://adminmrobo.github.io/optimization_3d_map/) | 3D地形、誤差を高さで（4・6章）、ビルド・図のモジュール |
| [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) | 同じ方眼の上のデータ（6章） |
| [ベクトルDB研究室](https://adminmrobo.github.io/vector_db_lab/) · [テンソル研究室](https://adminmrobo.github.io/what_is_tensor/) | 埋め込みと高次元の点（6章） |
| [偶然の科学統計学](https://adminmrobo.github.io/statistics_note/) | 標準化スコア（1・6章） |

## フォルダ

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

再生成: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
検査: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## 図

16ビットRPGのドット絵の表紙8枚（`img/cover_*.webp`、480×270のグリッドをNEAREST法で4倍に拡大した1920×1080のロスレスWebP）が入っています。指示文は `docs/IMAGE_PROMPTS.md`。

## 著作権

キャラクターの名前・設定・絵は著作権者の安尚善の許可なく使用できません。数字・顧客・都市の例は説明用であり、経営・投資の助言ではありません。

---

<a id="uz"></a>

# Biz qayerdamiz? — koordinatalar tizimi bo'yicha xaritalash (koordinatalar birinchi qadami)

Laboratoriyaning fazo, vektor, xarita va ma'lumot materiallaridan **faqat asosiy koordinatalar tizimini** olib, birinchi marta kelganlar ketma-ket kuzata oladigan qilib qayta yozilgan ma'ruza qo'llanmasi. Hamkor kitob **«Optimallashtirish birinchi qadami»** «qayerga borish kerak?»ni so'rasa, bu seriya undan oldingi «Biz qayerdamiz?» savoliga javob beradi.

Doktor ma'ruza qiladi, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, tinglovchilar Sia, Moa, X1, X2, X3. Laboratoriyaning texnik bo'lmagan kishilar uchun uslubi (ai-lab-explainer-plain v1.3, oq fon, «kunduzgi laboratoriya») asosida.

- Sayt: https://adminmrobo.github.io/hello_space_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| bob | Fayllar | Mazmun | Ilova: o'yin va namoyish |
|---|---|---|---|
| Mundarija | `index.html` | Dars rejasi, ma'ruzaxona odamlari, hamkor kitoblar haqida, qayta yozilgan laboratoriya materiallari | — |
| 1-bob To'g'ri chiziq | `01_number_line.html` | Boshlang'ich nuqta, yo'nalish, shkala, nol qavatsiz lift, Selsiy va Farengeyt, standartlashtirilgan chizgʻich | Chizgʻich tarjimoni (4-nashr) |
| 2-bob Tekislik | `02_plane.html` | O'tirish jadvali tartibi, to'g'ri masofa 5 va yo'l masofa 7, nuqta va strelka | Masofa aytib beradigan xazina ovi · GPS (4-nashr) |
| 3-bob Qutb koordinatalari | `03_polar.html` | (3, 4) = (5, 53.1°), pitsa chekkasi, dekabr va yanvar soat fermasi | Radar boshqaruv xonasi (4-nashr) |
| 4-bob Fazoviy koordinatalar | `04_space.html` | Soya + balandlik, (2, 3, 6) → 7, to'r, silindr va globus chizgʻichlari | Dron yetkazib berish (4-nashr) |
| 5-bob Yer va xarita | `05_earth_map.html` | Kenglik va uzunlik, 1 gradus uzunlik = 111.2 km × cos(kenglik), Merkator va xaritalashning narxi | Yer yetkazib berish markazi (4-nashr) |
| 6-bob Ma'lumot koordinatalari | `06_data_space.html` | Xususiyatlar fazosi, standartlashtirgach masofa, n o'lchamli, koordinatalar ustidagi xato relyefi → Optimallashtirish birinchi qadami | Kupon mas'uli · Eng yaqin qo'shni (4-nashr) |
| Oxirgi bob | `practice/index.html` | Amaliy mashq maydoni: Yer yetkazib berish markazi, boshqaruv minorasi, omborxona, tavsiya do'koni (manzil oxiri `#ship` `#radar` `#ware` `#shop`) | 12 ta missiya |

Barcha sahifalar oq fonli yagona HTML fayl (tashqi so'rov — bitta shrift). Grafiklar va 3D Canvas bilan chiziladi; 3D ni sudrab yoki ko'rinish tugmalari va strelka tugmalari bilan aylantirish mumkin. Sahifa oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya to'plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nusxaga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qayta yozilgan laboratoriya materiallari

| Material | Qayerdan olingan |
|---|---|
| [Chizgʻich va transportir xonasi](https://adminmrobo.github.io/euclidean_space_lab/) | To'r, chizg'ich, transportir, strelka (1, 2, 4-boblar) |
| [Vektor tahlil laboratoriyasi](https://adminmrobo.github.io/vector_analysis_lab/) | To'rtta chizg'ich, pitsa, dekabr va yanvar, 1 gradus meridian, Grenlandiya (3–5-boblar) |
| [Koordinata o'qidagi idish · Optimallashtirish birinchi qadami](https://adminmrobo.github.io/optimization_3d_map/) | 3D relyef, xatoni balandlikda ko'rsatish (4·6-boblar), qurish va chizish modullari |
| [Mashinali o'qitish modellari atlasi](https://adminmrobo.github.io/machine_learning_model_atlas/) | Bir to'rdagi ma'lumotlar (6-bob) |
| [Vektor DB laboratoriyasi](https://adminmrobo.github.io/vector_db_lab/) · [Tenzor laboratoriyasi](https://adminmrobo.github.io/what_is_tensor/) | Embedding va yuqori o'lchamli nuqtalar (6-bob) |
| [Tasodif fanining statistikasi](https://adminmrobo.github.io/statistics_note/) | Standartlashtirilgan ball (1, 6-boblar) |

## Papka

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Qayta qurish: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Tekshirish: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Rasm

16-bit RPG piksel-art muqova 8 ta (`img/cover_*.webp`, 480×270 to'rni NEAREST bilan 4 barobar kattalashtirilgan 1920×1080 yo'qotishsiz WebP) mavjud. Ko'rsatma: `docs/IMAGE_PROMPTS.md`.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilmaydi. Raqam, mijoz va shahar misollari tushuntirish uchun; boshqaruv yoki investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Где я нахожусь? — Отображение через систему координат (Первые шаги в координатах)

Это пособие в формате лекции, в котором из созданных лабораторией материалов о пространстве, векторах, картах и данных отобраны **только базовые системы координат**, переписанные так, чтобы новички могли идти по ним шаг за шагом. Парный выпуск **«Первые шаги к оптимизации»** спрашивает «Куда идти?», а эта серия отвечает на вопрос, который стоит раньше: «Где я нахожусь?».

Это формат лекционного зала: доктор читает лекцию, помощники — ассистент Хару, исследователь-дрозофила и АбаБот — помогают, а слушатели Сия, Моа, X1, X2 и X3 участвуют. Соблюдается стиль для непрофессионалов (ai-lab-explainer-plain v1.3, «Лаборатория днём» на белом фоне).

- Сайт: https://adminmrobo.github.io/hello_space_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| глава | Файлы | Содержание | Приложение: игры и демонстрации |
|---|---|---|---|
| Оглавление | `index.html` | План курса, люди в лекционном зале, пояснение о парном выпуске, переписанные материалы лаборатории | — |
| Глава 1. Числовая прямая | `01_number_line.html` | Точка отсчёта, направление, шкала, лифт без нулевого этажа, Цельсий и Фаренгейт, стандартизированная линейка | Переводчик линейки (4-е изд.) |
| Глава 2. Координатная плоскость | `02_plane.html` | Порядок пар в таблице мест, прямое расстояние 5 и расстояние по переулкам 7, точки и стрелки | Охота за сокровищами по расстоянию · GPS (4-е изд.) |
| Глава 3. Полярные координаты | `03_polar.html` | (3, 4) = (5, 53.1°), край пиццы, циферблат с декабрём и январём | Диспетчерская радара (4-е изд.) |
| Глава 4. Пространственные координаты | `04_space.html` | Тень + высота, (2, 3, 6) → 7, линейки сетки, цилиндра и глобуса | Доставка дроном (4-е изд.) |
| Глава 5. Земля и карты | `05_earth_map.html` | Широта и долгота, длина градуса долготы = 111.2 км × cos(широта), плата за проекцию Меркатора | Распределительный центр на Земле (4-е изд.) |
| Глава 6. Координаты данных | `06_data_space.html` | Пространство признаков, расстояние после стандартизации, n-мерность, рельеф ошибки на координатах → «Первые шаги к оптимизации» | Менеджер купонов · ближайший сосед (4-е изд.) |
| Последняя глава | `practice/index.html` | Практический полигон: распределительный центр на Земле, диспетчерская вышка, складской комплекс, рекомендации в магазине (суффиксы адреса `#ship` `#radar` `#ware` `#shop`) | 12 миссий |

Каждая страница — один HTML-файл на белом фоне (внешний запрос только на шрифт). Графики и 3D нарисованы напрямую на Canvas; 3D можно вращать перетаскиванием или клавишами-стрелками и кнопками вида. В конце страницы есть указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Языки

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматическое переключение: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу языковой версии, она откроется сразу.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Переписанные материалы лаборатории

| Материал | Где использован |
|---|---|
| [Комната линейки и транспортира](https://adminmrobo.github.io/euclidean_space_lab/) | Сетка, линейка, транспортир, стрелки (главы 1, 2, 4) |
| [Лаборатория векторного анализа](https://adminmrobo.github.io/vector_analysis_lab/) | Четыре линейки, пицца, декабрь и январь, долгота в 1 градус, Гренландия (главы 3–5) |
| [Сосуды на осях координат · Первые шаги к оптимизации](https://adminmrobo.github.io/optimization_3d_map/) | 3D-рельеф, ошибка как высота (главы 4, 6), модули сборки и рисования |
| [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) | Данные на той же сетке (глава 6) |
| [Лаборатория векторной БД](https://adminmrobo.github.io/vector_db_lab/) · [Лаборатория тензоров](https://adminmrobo.github.io/what_is_tensor/) | Эмбеддинги и точки в высоком измерении (глава 6) |
| [Статистика в науке о случайности](https://adminmrobo.github.io/statistics_note/) | Оценки стандартизации (главы 1, 6) |

## Папка

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Пересборка: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Проверка: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Рисунок

В папке есть 8 обложек в стиле 16-битной RPG-пиксельной графики (`img/cover_*.webp`: сетка 480×270, увеличенная в 4 раза методом NEAREST, итог 1920×1080, WebP без потерь). Инструкции — в `docs/IMAGE_PROMPTS.md`.

## Авторское право

Имена персонажей, сюжет и иллюстрации защищены авторским правом; использование без разрешения автора Ан Сансуна запрещено. Числа, клиенты и города в примерах приведены для пояснения и не являются рекомендациями по управлению или инвестициям.

---

<a id="vi"></a>

# Tôi đang ở đâu? — Ánh xạ theo hệ tọa độ (Bước đầu tọa độ)

Đây là hướng dẫn kiểu bài giảng, lấy **chỉ những hệ tọa độ cơ bản** từ các nội dung không gian, vector, bản đồ và dữ liệu mà phòng thí nghiệm đã làm, viết lại để người mới có thể đi theo từng bước. Nếu bản đi kèm **"Bước đầu tối ưu"** hỏi "Phải đi đâu?", chuỗi này đảm nhận câu hỏi trước đó: "Tôi đang ở đâu?".

Hình thức là lớp học: tiến sĩ giảng, trợ giảng Haru, nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, học viên Sia, Moa, X1, X2, X3 nghe. Theo bản dành cho người không chuyên (ai-lab-explainer-plain v1.3, "phòng thí nghiệm ban ngày" nền trắng).

- Trang web: https://adminmrobo.github.io/hello_space_lab/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| chương | Tệp | Nội dung | Phụ lục trò chơi·trình diễn |
|---|---|---|---|
| Mục lục | `index.html` | Lịch học, người trong lớp, giới thiệu bản đi kèm, nội dung phòng thí nghiệm đã viết lại | — |
| Chương 1 Đường thẳng số | `01_number_line.html` | Điểm gốc, hướng, vạch chia, thang máy không có tầng 0, Celsius·Fahrenheit, thước chuẩn hóa | Phiên dịch thước (bản 4) |
| Chương 2 Mặt phẳng tọa độ | `02_plane.html` | Cặp số như sơ đồ ghế ngồi, khoảng cách thẳng 5 và khoảng cách đường đi 7, điểm và mũi tên | Trò tìm kho báu chỉ cho khoảng cách · GPS (bản 4) |
| Chương 3 Tọa độ cực | `03_polar.html` | (3, 4) = (5, 53,1°), viền bánh pizza, mặt đồng hồ tháng 12 và tháng 1 | Phòng điều khiển radar (bản 4) |
| Chương 4 Tọa độ không gian | `04_space.html` | Bóng + chiều cao, (2, 3, 6) → 7, thước lưới·thước trụ·thước quả địa cầu | Giao hàng drone (bản 4) |
| Chương 5 Trái Đất và bản đồ | `05_earth_map.html` | Vĩ độ·kinh độ, độ dài 1 độ kinh tuyến = 111,2 km × cos(vĩ độ), Mercator và cái giá của ánh xạ | Trung tâm phân phối Trái Đất (bản 4) |
| Chương 6 Tọa độ của dữ liệu | `06_data_space.html` | Không gian đặc trưng, khoảng cách sau chuẩn hóa, không gian n chiều, địa hình sai số trên tọa độ → Bước đầu tối ưu | Người phụ trách phiếu giảm giá · Láng giềng gần nhất (bản 4) |
| Chương cuối | `practice/index.html` | Phòng thực hành: trung tâm phân phối Trái Đất·tháp điều khiển·kho hàng·cửa hàng gợi ý (địa chỉ kết thúc bằng `#ship` `#radar` `#ware` `#shop`) | 12 nhiệm vụ |

Mọi trang là một file HTML nền trắng (chỉ một yêu cầu bên ngoài là phông chữ). Đồ thị và 3D được vẽ trực tiếp bằng Canvas; 3D có thể kéo hoặc xoay bằng nút góc nhìn hay phím mũi tên. Cuối trang có chỉ mục tri thức (`#kg`) và gói bản thể học·thư mục (`#export`).

## Ngôn ngữ

Chuỗi này có bản gốc tiếng Hàn và 6 bản ngôn ngữ khác để đọc.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hello_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung phòng thí nghiệm đã viết lại

| Nội dung | Dùng ở đâu |
|---|---|
| [Phòng thước và thước đo góc](https://adminmrobo.github.io/euclidean_space_lab/) | Lưới·thước·thước đo góc·mũi tên (Chương 1·2·4) |
| [Phòng phân tích vector](https://adminmrobo.github.io/vector_analysis_lab/) | Bốn loại thước, pizza, tháng 12 và tháng 1, 1 độ kinh tuyến, Greenland (Chương 3·4·5) |
| [Chậu trên trục tọa độ · Bước đầu tối ưu](https://adminmrobo.github.io/optimization_3d_map/) | Địa hình 3D, sai số thành độ cao (chương 4·6), mô-đun build·hình |
| [Bảo tàng mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) | Dữ liệu trên cùng một lưới (Chương 6) |
| [Phòng cơ sở dữ liệu vector](https://adminmrobo.github.io/vector_db_lab/) · [Phòng tensor](https://adminmrobo.github.io/what_is_tensor/) | Embedding và điểm trong không gian nhiều chiều (chương 6) |
| [Khoa học thống kê tình cờ](https://adminmrobo.github.io/statistics_note/) | Điểm chuẩn hóa (Chương 1·6) |

## Thư mục

```
.
├─ index.html · 01~06_*.html · practice/index.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ ch1.py ~ ch6.py · index.py · practice.py   장마다 본문·대사·실험·게임·퀴즈·지식 색인 정의
│  ├─ gen.py          같은 틀(표지·3줄 상자·강의실·단계·부록·정리·아웃트로)로 *.src.html 생성
│  ├─ kg_defs.py      지식 색인·참고문헌·서지 → build/kg/
│  ├─ space.js        계산(거리·극좌표·원통·지구본·위도경도·메르카토르·표준화)과 2D 평면·판 넘기기 게임 모듈
│  ├─ common.css · common.js · sprites96.js   공용 디자인·모듈·캐릭터 팩 (optimization_3d_map에서 가져옴)
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit)
│  └─ build.js        조립
├─ code/
│  ├─ check_numbers.js    모든 "숫자로 한 번 해 보기"·게임 정답 검산
│  ├─ check_missions.py   부록 게임 24판·연습장 미션 12개 판정 검사 (조작 전에는 통과하지 않는지 포함)
│  ├─ check_browser.py    390·1280px 가로 넘침·콘솔 오류·빈 캐릭터 그림 검사
│  ├─ check_words.sh      금지 단어 0건 검사
│  ├─ make_og.py · make_docs.py · shot.py
├─ docs/PLAN.md · TEACHING_REVIEW.md · IMAGE_PROMPTS.md
├─ img/      픽셀 표지 8장, og/ 공유 미리보기 960×540
└─ cover_manifest.json   표지 현황판 연결
```

Tạo lại: `python3 build/gen.py index ch1 ch2 ch3 ch4 ch5 ch6 practice && python3 build/kg_defs.py && node build/build.js`
Kiểm tra: `node code/check_numbers.js && python3 code/check_missions.py && python3 code/check_browser.py && sh code/check_words.sh`

## Hình

Có 8 ảnh bìa pixel art kiểu RPG 16-bit (`img/cover_*.webp`, lưới 480×270 phóng 4 lần NEAREST thành WebP không mất dữ liệu 1920×1080). Lời nhắc tạo ảnh ở `docs/IMAGE_PROMPTS.md`.

## Bản quyền

Tên, thiết lập và tranh nhân vật thuộc bản quyền của tác giả Ahn Sangsun, không được dùng nếu chưa được phép. Số liệu, khách hàng và thành phố trong ví dụ chỉ để minh họa, không phải khuyến nghị kinh doanh hay đầu tư.
