# Basic
* reflow : DOM의 변화가 일어날 때 레이아웃을 새로 구성하면서 계산하는 것.
* repaint : 색상변경과 같은 레이아웃에 관계없는 것들을 처리하는 것.
* DOM, Virtual DOM

# 손쉽게 초기환경 설정하기
1. git clone https://github.com/velopert/react-skeleton.git – 프로젝트 클론하기
2. npm install – Dependency 설치하기
3. npm start – 개발 서버 실행하기 (포트: 7777)

# props & state
props
* 변하지 않는 데이터를 할당한다.
* parent 컴포넌트에 의해 값이 변경될 수 있다. 
* 컴포넌트 내부에서 변경될 수 없다.
state
* 유동적인 데이터를 할당한다.
* parent 컴포넌트에 의해 값이 변경될 수 없다.
* 컴포넌트 내부에서 변경될 수 있다.