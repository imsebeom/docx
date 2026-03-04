# DOCX 스킬 (Claude Code)

python-docx를 사용하여 Word 문서(.docx)를 생성·분석·편집하는 Claude Code 스킬.

## 기능

- **문서 생성**: 새 문서 또는 템플릿 기반 작성
- **서식 분석**: 기존 문서의 스타일, 글꼴, 크기 분석
- **한국어 글꼴**: eastAsia 속성 자동 설정
- **표 생성**: autofit 해제 + 열 너비 직접 설정 패턴

## 설치

### Claude Code 스킬로 설치

```
~/.claude/skills/docx/ 에 이 리포의 파일을 복사
```

### 의존성

```bash
pip install python-docx markitdown
```

## 구성 파일

| 파일 | 설명 |
|------|------|
| `SKILL.md` | 스킬 메타데이터 + 메인 가이드 |
| `creating.md` | 새 문서 생성 가이드 (표 생성 필수 패턴 포함) |
| `template-writing.md` | 템플릿 기반 작성 가이드 |
| `analyzing.md` | 서식/스타일 분석 가이드 |
| `scripts/analyze_styles.py` | DOCX 스타일 분석 스크립트 |

## 사용법

### 서식 분석

```bash
python scripts/analyze_styles.py document.docx
```

### 텍스트 추출

```bash
python -m markitdown document.docx
```

## 핵심 원칙

1. **템플릿 우선**: 기존 docx를 템플릿으로 사용하여 스타일 상속
2. **표는 반드시 autofit 해제**: `create_table()` 헬퍼 필수 사용
3. **한국어 글꼴**: `eastAsia` 속성도 반드시 설정

## 라이선스

MIT
