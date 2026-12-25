# quant-data 실행 명령어 레퍼런스

> 이 파일은 실행 명령어의 **단일 SoT(Source of Truth)** 입니다.
> README.md 등 다른 문서에는 실행 명령어를 기재하지 않으며, 필요 시 이 문서를 참조합니다.
> 관련 규칙: 전역 `~/.claude/CLAUDE.md` 「개인 프로젝트 공통」

---

## 갱신

받기 → 판정 → 가공(합성 · 검증 표) → 쓰기 → 매니페스트(`storage/manifest.json`). 비정상이나 신규 일자 실패가 하나라도
있으면 원인을 내고 **아무 파일도 쓰지 않은 채** 종료 코드 1 로 끝난다.

```bash
# 받을 마지막 날은 기본 그저께 (뉴욕에서 그날 봉이 끝나기 전인 날은 빠진다)
uv run python scripts/update.py
uv run python scripts/update.py --end 2026-11-06

# 멈춘 뒤 사람이 정한 자료에만 — 옛 값 · 옛 끝날 그대로 / 이번 응답으로 덮어씀 (여러 번 줄 수 있다)
uv run python scripts/update.py --exclude QQQ
uv run python scripts/update.py --accept QQQ

# 받지 않고 지금 파일로 가공 · 매니페스트만 — 가공 코드를 고친 뒤. 기준일은 매니페스트의 것
uv run python scripts/update.py --no-fetch
```

비트코인은 뉴욕이 아니라 UTC 하루(한국 09:00 에 바뀐다)를 따르고, Coin Metrics 는 그날 값을 다음 날 UTC 새벽에 채운다. `--end` 로
아직 끝나지 않은 비트코인 날을 주면 갱신이 「아직 끝나지 않은 날」로 멈추고 출처마다 다시 실행할 시각과 지금 받을 수 있는 `--end` 를
알려 준다 — 데이터 오류가 아니라 허용 목록에 적지 않는다. 기본값(그저께)은 걸리지 않는다.

신규 일자 검사에 걸린 날은 `storage/records/allowlist.csv` 에 `종목,날짜,검사,사유,근거` 한 줄을 적고 다시 실행한다.

매니페스트에 오른 적 없는 고정 자료가 있으면 그 갱신이 한 번 받는다 — 국내(KRX) 자료가 들면 `.env` 의 KRX 계정이 필요하고
오래 걸린다(최초 수집의 기록은 `docs/research/시세_받기_판정.md` 6.9). 그때 `--no-fetch` 는 멈춘다.

매니페스트(`storage/manifest.json`)와 데이터 파일이 어긋나면(매니페스트 없음 · 빠진 파일 · 목록 밖 파일 · 첫날 · 끝날 · 행 수) 받든 안 받든 받기 전에 멈춘다 — 둘을 같은 커밋에서 함께 git 이력에서 되살린다.

## 내보내기

사용처 저장소의 받는 폴더(그 안에 `quant_data_files.txt` 목록)로 복사한다. 표준 라이브러리만 써서 파이썬 3.10 이상의 `python3`
면 가상환경 없이 돈다 — macOS 기본 `/usr/bin/python3`(3.9)는 안내와 함께 멈춘다.

`.python-version` 은 `3.12` 까지만 적는다 — 끝자리까지 적었는데 pyenv 에 그 버전이 없으면, 아래 `python3` 가 에러 없이 다른 버전으로 바뀐다.

```bash
python3 scripts/export.py --to ../quant/storage/stock
python3 scripts/export.py --to ../quant/storage/futures
python3 scripts/export.py --to ../verify-lab/storage/market
```

---

## 품질 검증

```bash
# 전체 검증 (Ruff + PyRight + Pytest)
uv run python validate_project.py

# 테스트 + 커버리지만
uv run python validate_project.py --cov
```

## 코드 포맷

```bash
# 포맷 적용 (품질 검증 직전에 — 어긋난 파일이 있으면 검증이 실패한다)
uv run ruff format .
```
