# PDF 텍스트 추출 프로그램

이 프로그램은 `repository/pdfs` 폴더에 있는 모든 PDF 파일에서 텍스트를 추출합니다.

## 설치 방법

1. 필요한 패키지 설치:
```bash
pip install -r requirements.txt
```

## 사용 방법

프로그램 실행:
```bash
python extract_pdf_text.py
```

## 출력

- 추출된 텍스트는 `repository/extracted_texts/` 폴더에 저장됩니다.
- 각 PDF 파일마다 동일한 이름의 `.txt` 파일이 생성됩니다.
- 파일명 예시: `Attention Is All You Need-1706.03762v7.txt`

## 주의사항

- 일부 PDF 파일은 이미지 기반이거나 복잡한 레이아웃을 가지고 있어 텍스트 추출이 완벽하지 않을 수 있습니다.
- 더 나은 추출 결과를 원한다면 `pdfplumber` 라이브러리를 사용하는 것을 고려해보세요.

