
# 설정 가이드 (KR)

이 페이지는 UPbit 가상화폐 거래 봇을 설정하는 가이드를 제공합니다. Python 버전 및 의존성 등 일부 세부 사항은 프로젝트 진행에 따라 변경될 수 있습니다.

---

## 사전 요구 사항:
- **Python 버전**: (추후 업데이트 예정)
- **필수 라이브러리**: (추후 업데이트 예정)

로컬 컴퓨터에 Python이 설치되어 있는지 확인하세요. Python 버전은 다음 명령어로 확인할 수 있습니다:
```bash
python --version
```

---

## 설치 단계:
1. **저장소 클론**:  
   저장소가 준비되면 다음 명령어로 로컬 컴퓨터에 클론합니다:
    ```bash
    git clone https://github.com/vimpelican/upbit-bollinger-trader.git
    ```

2. **프로젝트 디렉토리로 이동**:
    ```bash
    cd repository
    ```

3. **의존성 설치**:  
   정확한 의존성은 프로젝트가 진행됨에 따라 추가될 예정입니다. 일반적으로 `pandas`, `numpy`, `ccxt`와 같은 라이브러리가 필요할 수 있습니다. 설치 명령어는 다음과 같습니다:
    ```bash
    pip install -r requirements.txt
    ```

---

## 환경 설정:
UPbit API와 상호작용하려면 `.env` 파일에 API 키를 추가해야 합니다.

1. 루트 디렉토리에 `.env` 파일을 생성합니다.
2. UPbit API 자격 증명을 추가합니다:
```env
UPBIT_API_KEY=your_api_key
UPBIT_SECRET_KEY=your_secret_key
```

---

## 추후 업데이트:
프로젝트가 진행됨에 따라 Python 버전, 의존성, 그리고 특별한 설정이 필요할 경우 이 페이지에 업데이트될 예정입니다. 변경 사항이 있을 때 다시 확인해 주세요.