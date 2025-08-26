## 구성
1. KEM 키 생성, 캡슐화, 디캡슐화
2. ML-DSA 키 생성, 서명, 검증
3. 메모리 zero out

## 설치

### Linux(Ubuntu)
1. 의존성 설치
* sudo apt install build-essential cmake ninja-build libssl-dev 
2. liboqs 소스 다운로드
* git clone -b main https://github.com/open-quantum-safe/liboqs.git
* cd liboqs 
3. 빌드 디렉토리 생성 및 설정
*  mkdir build && cd build
* cmake -GNinja -DCMAKE_INSTALL_PREFIX=/usr/local .. 
4. 컴파일 및 설치
* ninja 
* sudo ninja install

4.1 
* 만약 ninja를 실행하는 과정 중에서 오류가 발생하면 다음과 같이 실행 (openssl에서 미지원하도록 설정)
* cd liboqs/build
* rm -rf *  # 기존 빌드 파일 정리
* cmake -GNinja \
*     -DCMAKE_INSTALL_PREFIX=/usr/local \
*     -DOQS_USE_OPENSSL=OFF \
*     ..
* ninja
* sudo ninja install
* 
* liboqs는 openssl 3.0 이상에서 지원을 제공하는데 현재 참고하는 openssl 의 버전이 낮아서 발생하는 문제 

5. 라이브러리 경로 및 업데이트
* sudo ldconfig
6. 설치 확인 테스트 (다음과 같이 c 파일 생성 후, 실행)

#include <oqs/oqs.h> 
#include <stdio.h> 
int main() { printf("liboqs version: %s\n", OQS_VERSION_TEXT); return 0; }

`gcc -o test test.c -loqs`

### SO 파일 생성 (-DBUILD_SHARED_LIBS=ON 을 활성화 해야 함)
* cd ~/liboqs/liboqs
* mkdir -p build
* cd build
* cmake -DBUILD_SHARED_LIBS=ON ..
* make

### Windows

1. CMake 설치 필요(Windows x64 Installer)
* https://cmake.org/download/
* 설치 중 "Add CMake to the system PATH" 옵션 체크

2. liboqs 소스 다운로드
* PowerShell 관리자 권한 접근
* git clone https://github.com/open-quantum-safe/liboqs.git
* cd liboqs

3. 빌드 및 설치 시작 (계속 Powershell에서 수행)
* mkdir build cd build
* cmake .. -DCMAKE_INSTALL_PREFIX="C:\liboqs" -DBUILD_SHARED_LIBS=ON -DCMAKE_WINDOWS_EXPORT_ALL_SYMBOLS=TRUE -DOQS_USE_OPENSSL=OFF

4. 빌드 실행
* cmake --build . --config Release --parallel 4

5. 설치 실행
* cmake --build . --target install --config Release 

* bin 폴더와 lib 폴더, include 내에 각각 dll, lib, 헤더 파일 존재하니 꺼내쓰면 됨






