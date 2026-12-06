# Analyze_vibration

Vibration Lab — 스마트폰 카메라로 진동을 계측·가시화·평가하는 단일 HTML 앱.

- 실행: https://swha9366-lang.github.io/Analyze_vibration/
- 실시간 카메라 측정, 촬영 영상 분석, 변위·속도·가속도 컨투어와 방향 화살표, FFT 스펙트럼, 저장·불러오기, 보고서
- 가속도계·진동계 CSV 불러오기(FFT, 속도·변위 환산, 기준 판정) — 카메라 결과와 한 보고서로 통합
- 기준 선택형 위험도 판정: ISO 20816-3, ASME OM Part 3, Energy Institute AVIFF T7, Wachel·SwRI 선도, VDI 3842(근사), 사용자 정의 — 기준별 판정기준·평가방법 표시와 주파수–진폭 판정 선도
- 설치형(PWA): 홈 화면에 추가하면 인터넷 없이도 동작. PC에서는 index.html 파일을 직접 열어도 됨
- 카메라 사용에는 https 접속이 필요합니다.
- 기준 수치는 적용 전 반드시 해당 기준 원문으로 확인하세요.
