
WIKI for TeamProject

Members: 22200750 ChoiYera, 22200762 ChoiJiwon






# 주제

저희 팀의 주제는 휴가 관리 프로그램을 구현하는 것입니다.

직원 / 관리자 버전을 둘 다 구현합니다.





# 코드
코드에 대한 설명(구조체 변수명, 각 함수명과 설명)을 제공합니다.

## 구조체 변수
구조체 변수의 이름은 infomation에서 앞글자 4개를 따온 Info입니다.

구조체 변수의 memeber는 다음과 같습니다.

char name[20]: 사용자의 이름을 저장합니다.

char department[40]: 사용자의 부서명을 저장합니다.

char start[10]: 휴가 시작일을 저장합니다. "20230506"과 같이 저장합니다.

char end[10]: 휴가 종료일을 저장합니다.

char approval: 처리 상태를 저장합니다. 미처리는 '-', 허가는 'Y', 불허는 'N'와 같이 저장합니다.




## 직원 함수


## 관리자 함수
파라미터는 현재 미정, 추후 논의

int selectmenu_Manager(); // 관리자에게 제공되는 메뉴들을 보여주는 함수입니다. 해당 반환 값을 통해 수행할 함수를 결정합니다.

void approve_Manager(); // 미처리된 휴가를 처리하게 하는 함수입니다.

void readList_Manager(); // 현재 휴가 명단을 조회합니다.

int deletelist_Manager(); // 현재 휴가 명단에서 일부를 삭제하는 기능을 수행하는 함수입니다.

void loadData_Manager(); // 저장된 명단을 불러오는 함수입니다.

void saveData_Employee(); // 변경된 데이터를 저장하는 함수입니다.

int searchName_Manager(); // 이름을 검색하여 그에 일치하는 정보를 찾는 함수입니다. 다른 함수에서 사용될 예정입니다.





# 알고리즘

