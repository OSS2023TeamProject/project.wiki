
WIKI for TeamProject

Members: 22200750 ChoiYera, 22200762 ChoiJiwon


README.md : https://github.com/OSS2023TeamProject/project/blob/main/README.md




# 주제

저희 팀의 주제는 휴가 관리 프로그램을 구현하는 것입니다.

직원 / 관리자 버전을 둘 다 구현합니다.





# 코드
코드에 대한 설명(구조체 변수명, 각 함수명과 설명)을 제공합니다.

## 구조체 변수
구조체 변수의 이름은 information에서 앞글자 3개를 따온 Inf입니다.

구조체 변수의 memeber는 다음과 같습니다.

char name[20]: 사용자의 이름을 저장합니다.

char department[40]: 사용자의 부서명을 저장합니다.

char start[10]: 휴가 시작일을 저장합니다. "20230506"과 같이 저장합니다.

char end[10]: 휴가 종료일을 저장합니다.

char approval: 처리 상태를 저장합니다. 미처리는 '-', 허가는 'Y', 불허는 'N'와 같이 저장합니다.




## 직원 함수

int selectMenu_Employee() : 직원용 메뉴를 보여주는 함수

int addlist_Employee(Inf* a[], int index) : 휴가 신청 함수

int readlist_Employee(Inf* a[], int index) : 휴가 조회 함수

int deletelist_Employee(Inf* a[], int index) : 휴가 삭제 함수

void updatelist_Employee(Inf* a[], int index) : 휴가 수정 함수

void saveData_Employee(Inf* a[], int index) : 휴가 저장 함수

int loadData_Employee(Inf* a[], int index) : 프로그램 시작 시 저장된 명단에서 정보를 불러오는 함수

int searchName_Employee(Inf* a[], int index) : 이름을 검색하여 해당 이름이 명단에 포함되어있는지 확인하는 함수, 해당 이름의 index를 반환, 만일 없을 시 -1을 반환

int checkDuplicated(Inf* a[], int index, char* name) : 휴가 신청시 중복되었는지 검사하는 함수


## 관리자 함수

int selectmenu_Manager() : 관리자용 메뉴를 보여주는 함수

void approve_Manager(Inf* a[], int index) : 미처리된 휴가를 해당 함수를 통해 승인 또는 미승인함.

void readList_Manager(Inf* a[], int index) : 휴가 명단 조회 함수

int deletelist_Manager(Inf* a[], int index) : 휴가 삭제 함수

int loadData_Manager(Inf* a[], int index) : 프로그램 시작 시 저장된 명단에서 정보를 불러오는 함수

void saveData_Manager(Inf* a[], int index); 변경된 사항을 명단에 저장하는 함수

int searchName_Manager(Inf* a[], int index); 이름을 검색하여 해당 이름이 명단에 포함되어있는지 확인하는 함수, 해당 이름의 index를 반환, 만일 없을 시 -1을 반환


# 한계점

- 중복 신청 불가능 : 휴가 명단에 이름이 저장되어있을 경우 신청 불가능
- 배열의 크기가 정적으로 할당되어 20명의 인원만 저장 가능

