# 아우디 KCC 대니곽 · 실시간 재고 & 현금 견적

아우디 KCC오토 대니곽의 고객 공유용 재고·현금 견적 페이지입니다.

- 주소: https://kwokdanny95.github.io/Audi-kcc/
- 구성: `index.html` (단일 파일, 재고 데이터 포함) + `images/`
- 카카오톡 공유 시 `아우디 KCC 대니곽 · 실시간 재고 & 현금 견적` 제목과 차량 이미지가 뜨도록 OpenGraph 메타태그가 들어 있습니다.
- 견적서 하단에서 성함·연락처를 입력하고 `견적 & 추가할인 상담 신청하기`를 누르면 견적 내용이 Web3Forms(access key `5155a253-…`)를 거쳐 키에 등록된 대니곽 메일함으로 바로 접수됩니다. (카카오톡 인앱 브라우저에서 `sms:` 링크가 막히는 문제 때문에 문자 대신 이메일 접수로 바꿨습니다. 이전 FormSubmit은 서비스 장애로 교체.)
- `전화 걸기(tel:01095514770)`, `문의 내용 복사`는 보조 버튼으로 함께 둡니다. 접수가 실패하면 이메일·문자·전화·복사 4버튼 시트가 자동으로 열립니다.
- Web3Forms 접수는 별도 활성화 절차 없이 바로 배달되며, 무료 한도는 월 250건입니다.

## 갱신 방법

소스는 Pickle 작업공간의 미니앱(`mini-apps/audi-kcc`)이며, 아래 두 단계로 이 저장소를 다시 만듭니다.

```
python3 ../../work/audi-kcc-src/tmp/build.py              # CRM 재고 → 미니앱 index.html
python3 ../../work/audi-kcc-src/tmp/publish_to_ghpages.py  # 미니앱 → 이 저장소(공개 웹용)
```

이후 `git add -A && git commit -m "재고 갱신" && git push` 하면 1~2분 안에 사이트에 반영됩니다.
