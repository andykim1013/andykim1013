<h1 align="center">의료 현장의 문제를 소프트웨어로 풉니다</h1>

<p align="center">
Java · Spring · Python으로 만들고, 결과를 직접 검증합니다.<br>
<b>프로젝트 8개</b> · <b>수상 2회</b> (학회 우수 포스터상, 캡스톤 디자인 대회 우수상)
</p>

## 프로젝트 한눈에 보기

| 프로젝트 | 기간 · 팀 | 내 역할 | 핵심 결과 |
|---|---|---|---|
| [**PINKSIGNAL**](#pinksignal)<br>유방암 영상 분류 AI | 2026.03 ~ 06<br>6명 | 모델 개발(ENG) | **정확도 92.98%** |
| [**MediCode**](#medicode)<br>병원 약품 기준정보 점검 | 2026.11 ~ 12<br>4명 | PM | **97.6% 자동 연결** |
| [**K-FinCheck**](#k-fincheck)<br>근거로 답하는 주식 정보 서비스 | 2026.10 ~ 11<br>4명 | PM · AI 서버 · 차트 | **AI 정답 7 → 13개** |
| [**X-ray Sinusitis CAD**](#x-ray-sinusitis-cad)<br>부비동염 판독 보조 | 2025.09 ~ 12<br>4명 | CM · 웹 화면 | **판단 근거 시각화** |
| [**3D Human Synthesis**](#3d-human-synthesis)<br>얼굴·전신 3D 통합 연구 | 2025.11 ~ 2026.01<br>연구 5명 | 학부연구생 · 제1저자 | **우수 포스터상** |
| [**Pill Care**](#pill-care)<br>복약 관리 앱 | 2025.03 ~ 06<br>7명 | CM · 앱 개발 | **약물 상호작용 경고** |
| [**Smart IV Monitoring**](#smart-iv-monitoring)<br>IoT 수액 모니터링 | 2024.10 ~ 12<br>4명 | PM · 앱 · 3D 케이스 | **실물 장치 완성** |
| [**MedQueue**](#medqueue)<br>병원 대기열 앱 | 2024.03 ~ 06<br>5명 | CM · 앱 개발 | **캡스톤 우수상** |

프로젝트 이름을 누르면 아래 설명으로, 설명의 이미지를 누르면 저장소로 이동합니다.

---

## PINKSIGNAL

<a href="https://github.com/andykim1013/pinksignal-breast-cancer-multimodal"><img src="./assets/projects/pink.png" width="100%" alt="PINKSIGNAL: 맘모그래피, 초음파, 병변 확대 영상(ROI)을 함께 분석해 유방 병변의 양성·악성을 분류하는 연구입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">맘모그래피, 초음파, 병변 확대 영상(ROI)을 함께 분석해 유방 병변의 양성·악성을 분류하는 연구입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.03 ~ 2026.06</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">6명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">치밀유방은 맘모그래피만으로 병변을 보기 어렵습니다. 따로 해석하던 두 영상을 한 모델이 함께 판단하게 했습니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 영상 3종을 올리면 양성·악성 확률 표시<br>• 확률에 따른 참고 등급과 소견 제공<br>• 모델이 주목한 영역을 윤곽선으로 표시</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">병변 영상을 함께 보는 <b>Dual-ROI 모델 구현</b>, 데이터 누수 점검, 재학습·재평가</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">같은 맘모그래피가 학습과 검증 양쪽에 들어가 점수가 부풀 수 있었습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">겹치지 않게 데이터를 다시 나누고 모델을 다시 학습·평가했습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">Accuracy <b>92.98%</b>, ROC AUC <b>0.9533</b> (검증 114건). 악성 29건 중 6건을 놓쳐 재현율 개선이 과제로 남았습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/python.svg" height="22" alt="Python">
<img src="./assets/tech/pytorch.svg" height="22" alt="PyTorch">
<img src="./assets/tech/dinov2.svg" height="22" alt="DINOv2">
<img src="./assets/tech/opencv.svg" height="22" alt="OpenCV">
<img src="./assets/tech/scikit-learn.svg" height="22" alt="scikit-learn">
<img src="./assets/tech/pandas.svg" height="22" alt="pandas">
<img src="./assets/tech/numpy.svg" height="22" alt="NumPy">
<img src="./assets/tech/tensorboard.svg" height="22" alt="TensorBoard">
<img src="./assets/tech/fastapi.svg" height="22" alt="FastAPI">
<img src="./assets/tech/html.svg" height="22" alt="HTML">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/pinksignal-breast-cancer-multimodal"><b>PINKSIGNAL 저장소 보기 →</b></a></p>

---

## MediCode

<a href="https://github.com/andykim1013/medicode-team"><img src="./assets/projects/med.png" width="100%" alt="MediCode: 병원 약품 목록의 보험코드를 심평원 표준코드와 비교해, 어긋난 품목을 찾고 처리·승인·기록하는 웹 시스템입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">병원 약품 목록의 보험코드를 심평원 표준코드와 비교해, 어긋난 품목을 찾고 처리·승인·기록하는 웹 시스템입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.11 ~ 2026.12</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">4명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">허가 취소나 양도양수로 쓸 수 없게 된 코드가 병원 목록에 남지 않게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 병원 품목과 표준코드 자동 연결<br>• 규칙 10개로 문제 품목 점검<br>• 제안한 사람과 다른 사람이 승인하고 이력 저장</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">주제 제안, <b>요구사항 31개 명세</b>, 개인 구현본의 <b>7개 기능</b>을 팀 통합본에 반영 (통합 작업은 팀원)</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">약품 1,803개를 약 31만 행의 표준코드와 사람이 일일이 비교하기 어려웠습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">제품·대표·포장 코드 순서로 자동 연결하고, 남은 품목에는 점수와 이유를 붙인 후보를 보여줬습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">팀 결과로 1,803개 중 <b>1,760개(97.6%) 자동 연결</b>, 통합 테스트 <b>36개 중 35개 통과</b>. 점검 규칙은 가상 품목으로만 확인했습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/java.svg" height="22" alt="Java">
<img src="./assets/tech/spring-boot.svg" height="22" alt="Spring Boot">
<img src="./assets/tech/spring-security.svg" height="22" alt="Spring Security">
<img src="./assets/tech/spring-batch.svg" height="22" alt="Spring Batch">
<img src="./assets/tech/mybatis.svg" height="22" alt="MyBatis">
<img src="./assets/tech/mariadb.svg" height="22" alt="MariaDB">
<img src="./assets/tech/flyway.svg" height="22" alt="Flyway">
<img src="./assets/tech/thymeleaf.svg" height="22" alt="Thymeleaf">
<img src="./assets/tech/javascript.svg" height="22" alt="JavaScript">
<img src="./assets/tech/gradle.svg" height="22" alt="Gradle">
<img src="./assets/tech/junit-5.svg" height="22" alt="JUnit 5">
<img src="./assets/tech/docker.svg" height="22" alt="Docker">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/medicode-team"><b>MediCode 저장소 보기 →</b></a></p>

---

## K-FinCheck

<a href="https://github.com/andykim1013/k-fincheck-team"><img src="./assets/projects/kf.png" width="100%" alt="K-FinCheck: 실시간 시세와 공시 실적을 한 화면에서 보고, 조회한 자료를 근거로 AI에게 질문하는 웹 서비스입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">실시간 시세와 공시 실적을 한 화면에서 보고, 조회한 자료를 근거로 AI에게 질문하는 웹 서비스입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.10 ~ 2026.11</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">4명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">여러 서비스에 흩어진 주식 정보를 모으고, AI가 숫자를 지어내지 않게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 실시간 시세와 선·캔들 차트<br>• 실적, 공시, 배당, 증권사 목표주가<br>• 출처와 기준 시점을 붙인 AI 답변</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">요구사항·API 명세, <b>AI 답변 정책과 AI 서버</b>, 차트·목표주가 화면 (실시간 시세 파이프라인은 팀원)</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">근거로 쓰려던 검색 결과는 약관상 AI에 넣을 수 없었고, AI가 근거 없는 숫자를 답할 수 있었습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">근거를 공시와 증권사 자료로 바꾸고, 조회 자료에 없는 숫자가 나오면 다시 생성하거나 표시하지 않게 했습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">내부 평가 15문항에서 정답이 <b>7개에서 13개</b>로 늘었습니다. 통합 테스트는 211건 중 <b>205건 통과, 실패 0건</b>입니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/java.svg" height="22" alt="Java">
<img src="./assets/tech/spring-boot.svg" height="22" alt="Spring Boot">
<img src="./assets/tech/spring-security.svg" height="22" alt="Spring Security">
<img src="./assets/tech/mybatis.svg" height="22" alt="MyBatis">
<img src="./assets/tech/kafka.svg" height="22" alt="Kafka">
<img src="./assets/tech/mariadb.svg" height="22" alt="MariaDB">
<img src="./assets/tech/python.svg" height="22" alt="Python">
<img src="./assets/tech/fastapi.svg" height="22" alt="FastAPI">
<img src="./assets/tech/openai-api.svg" height="22" alt="OpenAI API">
<img src="./assets/tech/nextjs.svg" height="22" alt="Next.js">
<img src="./assets/tech/react.svg" height="22" alt="React">
<img src="./assets/tech/javascript.svg" height="22" alt="JavaScript">
<img src="./assets/tech/junit-5.svg" height="22" alt="JUnit 5">
<img src="./assets/tech/pytest.svg" height="22" alt="pytest">
<img src="./assets/tech/docker.svg" height="22" alt="Docker">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/k-fincheck-team"><b>K-FinCheck 저장소 보기 →</b></a></p>

---

## X-ray Sinusitis CAD

<a href="https://github.com/andykim1013/xray-sinusitis-cad-system"><img src="./assets/projects/xray.png" width="100%" alt="X-ray Sinusitis CAD: 부비동 X-ray에서 염증 소견을 분류하고, 확률과 판단 위치를 함께 보여주는 웹 시제품입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">부비동 X-ray에서 염증 소견을 분류하고, 확률과 판단 위치를 함께 보여주는 웹 시제품입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2025.09 ~ 2025.12</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">4명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">AI가 결과만 내놓지 않고 왜 그렇게 판단했는지 확인할 수 있게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 4클래스·8클래스 모델 선택<br>• 클래스별 확률과 주의 영역 표시<br>• 의료진·환자 화면, 상담 챗봇</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">형상관리, <b>Flask 웹 화면</b>, 확률 그래프, 챗봇 시제품 (분류 모델과 주의 영역은 팀)</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">중간에 합류해 기존 모델 구조를 파악하느라 웹 개발이 일주일 가까이 밀렸습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">모델의 입력 형태를 읽어 전처리를 자동으로 맞추고, 화면에서 모델을 고르게 했습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">업로드부터 근거 확인, 상담까지 <b>한 화면으로 연결</b>했습니다. 지금은 모델 파일이 없어 화면과 챗봇만 실행됩니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/python.svg" height="22" alt="Python">
<img src="./assets/tech/tensorflow.svg" height="22" alt="TensorFlow">
<img src="./assets/tech/flask.svg" height="22" alt="Flask">
<img src="./assets/tech/opencv.svg" height="22" alt="OpenCV">
<img src="./assets/tech/scikit-learn.svg" height="22" alt="scikit-learn">
<img src="./assets/tech/pandas.svg" height="22" alt="pandas">
<img src="./assets/tech/numpy.svg" height="22" alt="NumPy">
<img src="./assets/tech/jupyter.svg" height="22" alt="Jupyter">
<img src="./assets/tech/html.svg" height="22" alt="HTML">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/xray-sinusitis-cad-system"><b>X-ray Sinusitis CAD 저장소 보기 →</b></a></p>

---

## 3D Human Synthesis

<a href="https://github.com/andykim1013/3D-Human-Synthesis"><img src="./assets/projects/3d.png" width="100%" alt="3D Human Synthesis: 사진에서 얼굴과 전신을 따로 복원한 뒤 하나의 3D 인체로 합치고, 합치는 방법을 비교한 연구입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">사진에서 얼굴과 전신을 따로 복원한 뒤 하나의 3D 인체로 합치고, 합치는 방법을 비교한 연구입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2025.11 ~ 2026.01</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">연구 5명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">전신의 구조를 지키면서 얼굴의 주름과 윤곽까지 살립니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• DECA로 얼굴, PIXIE/SMPL-X로 전신 복원<br>• 통합 방법 5가지 구현, 2가지 비교<br>• 유사도 5개 지표와 처리 시간 측정</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780"><b>통합 방법 구현</b>, 같은 조건에서 정량 평가, 학회 포스터 발표</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">두 모델은 사람을 표현하는 방식이 달라, 그냥 합치면 구조가 어긋나거나 얼굴의 세부가 사라졌습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">얼굴 값을 전신 모델에 넣어 이음새를 없애고, 주름과 윤곽을 표면에 다시 입혔습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780"><b>대한의용생체공학회 2026 춘계학술대회 우수 포스터상.</b> L1 오차가 <b>46% 줄었습니다</b> (사진 3장 기준).</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/python.svg" height="22" alt="Python">
<img src="./assets/tech/pytorch.svg" height="22" alt="PyTorch">
<img src="./assets/tech/deca.svg" height="22" alt="DECA">
<img src="./assets/tech/pixie.svg" height="22" alt="PIXIE">
<img src="./assets/tech/smpl-x.svg" height="22" alt="SMPL-X">
<img src="./assets/tech/jupyter.svg" height="22" alt="Jupyter">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/3D-Human-Synthesis"><b>3D Human Synthesis 저장소 보기 →</b></a></p>

---

## Pill Care

<a href="https://github.com/andykim1013/pill-care"><img src="./assets/projects/pill.png" width="100%" alt="Pill Care: 처방 이력 엑셀로 복약 알람을 만들고, 함께 먹으면 위험한 성분을 경고하는 Android 앱입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">처방 이력 엑셀로 복약 알람을 만들고, 함께 먹으면 위험한 성분을 경고하는 Android 앱입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2025.03 ~ 2025.06</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">7명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">여러 약을 먹는 사람이 위험한 조합을 피하고 제때 약을 먹게 돕습니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 처방 이력 엑셀로 알람 자동 등록<br>• 위험한 성분 조합과 금지 성분 경고<br>• 요일·주기별 알람, 캘린더 복용 체크</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">형상관리, <b>앱 화면과 기능 구현 참여</b>, 산출물 19종 검수</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">7명이 쓸 문서 규칙을 정했지만 번거롭다는 이유로 지켜지지 않았습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">규칙이 없을 때 생길 문제를 회의에서 설명하고, 이해했는지 확인한 뒤 다시 적용했습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">엑셀 등록부터 알람, 경고, 복용 체크까지 <b>앱 하나로 연결</b>하고 <b>산출물 19종</b>을 같은 형식으로 정리했습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/java.svg" height="22" alt="Java">
<img src="./assets/tech/android.svg" height="22" alt="Android">
<img src="./assets/tech/firebase.svg" height="22" alt="Firebase">
<img src="./assets/tech/apache-poi.svg" height="22" alt="Apache POI">
<img src="./assets/tech/gradle.svg" height="22" alt="Gradle">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/pill-care"><b>Pill Care 저장소 보기 →</b></a></p>

---

## Smart IV Monitoring

<a href="https://github.com/andykim1013/smart-iv-monitoring-esp32-firebase"><img src="./assets/projects/iv.png" width="100%" alt="Smart IV Monitoring: 수액의 무게로 투여 속도와 끝나는 시각을 계산해 앱으로 보여주는 IoT 시스템입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">수액의 무게로 투여 속도와 끝나는 시각을 계산해 앱으로 보여주는 IoT 시스템입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2024.10 ~ 2024.12</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">4명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">간호사가 병실에 가지 않아도 수액이 언제 끝나는지 알 수 있게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 무게와 물방울을 센서로 측정<br>• 속도와 종료 시각 자동 계산<br>• 앱에서 병실별 상태를 실시간 확인</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">일정 관리, <b>Android 앱과 Firebase 연결</b>, 3D 케이스 설계·출력 (장치 코드는 팀)</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">장치에서 MySQL로 직접 저장되지 않아 앱과 연결할 수 없었습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">팀에 일찍 알리고 2차 회의에서 구조를 다시 검토해 Firebase로 바꿨습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">센서부터 앱까지 이어지는 <b>실물 장치를 완성</b>하고 <b>300 g 측정 목표</b>를 달성했습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/cpp.svg" height="22" alt="C++">
<img src="./assets/tech/esp32.svg" height="22" alt="ESP32">
<img src="./assets/tech/arduino.svg" height="22" alt="Arduino">
<img src="./assets/tech/firebase.svg" height="22" alt="Firebase">
<img src="./assets/tech/java.svg" height="22" alt="Java">
<img src="./assets/tech/android.svg" height="22" alt="Android">
<img src="./assets/tech/csharp.svg" height="22" alt="C#">
<img src="./assets/tech/wpf.svg" height="22" alt="WPF">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/smart-iv-monitoring-esp32-firebase"><b>Smart IV Monitoring 저장소 보기 →</b></a></p>

---

## MedQueue

<a href="https://github.com/andykim1013/medqueue-xamarin"><img src="./assets/projects/medqueue.png" width="100%" alt="MedQueue: 외래 환자가 자기 순서와 예상 대기 시간을 실시간으로 확인하는 앱입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">외래 환자가 자기 순서와 예상 대기 시간을 실시간으로 확인하는 앱입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2024.03 ~ 2024.06</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">5명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">순서를 놓칠까 봐 대기실 모니터 앞을 지키지 않아도 되게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 진료과·의사별 실시간 대기 순서<br>• 예상 대기 시간 자동 계산<br>• 순서가 바뀌거나 가까워지면 알림</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">형상관리, <b>앱 화면과 기능 구현 참여</b>, 관리 문서 4종 작성, 산출물 19종 검토·승인</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">문서를 여러 번 고치면서 팀원마다 최신 파일을 다르게 알고 있었습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">버전과 파일 이름 규칙을 정하고 완료 → 검토 → 재작성 → 승인 순서를 만들었습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780"><b>캡스톤 디자인 대회 우수상 (2024.06).</b> 관리자가 순서를 바꾸면 환자 화면에 바로 반영됩니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="./assets/tech/csharp.svg" height="22" alt="C#">
<img src="./assets/tech/xamarinforms.svg" height="22" alt="Xamarin.Forms">
<img src="./assets/tech/firebase.svg" height="22" alt="Firebase">
</td></tr>
</table>

<p align="right"><a href="https://github.com/andykim1013/medqueue-xamarin"><b>MedQueue 저장소 보기 →</b></a></p>
