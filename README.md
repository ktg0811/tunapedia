# 튜나피디아 (tunapedia)

참치에 관한 모든 정보를 출처와 함께 모으는 한국어 위키예요. [MkDocs](https://www.mkdocs.org/)와 [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)로 만든 정적 사이트이고, GitHub Pages로 무료 공개해요.

## 로컬에서 미리 보기

Python 3.9 이상이 필요해요.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

브라우저에서 http://127.0.0.1:8000 을 열면 돼요. 파일을 저장하면 화면이 바로 새로고침돼요.

## 새 문서 추가하기

1. `templates/` 폴더에서 틀을 복사해요.
   - 어종 문서: `templates/species.md` (위쪽 `infobox` 항목이 오른쪽 정보 상자로 나와요)
   - 그 밖의 문서: `templates/general.md`
2. 맞는 분류 폴더에 영어 파일 이름으로 붙여넣어요. 예: `docs/species/longtail.md`
   - 분류 폴더: `species` 어종, `ecology` 생태, `fishing` 어업과 양식, `conservation` 자원 보호, `market` 유통과 가격, `food` 부위와 요리, `culture` 역사와 문화
3. `mkdocs.yml`의 `nav:`에서 해당 분류 아래에 한 줄을 추가해요. 예: `- 백다랑어: species/longtail.md`
4. 그 분류의 `index.md`에 있는 문서 목록에도 링크를 추가해요.
5. 문서 위쪽 `updated:` 날짜를 고쳐요.

### 쓰는 규칙

- 모든 사실에는 출처를 각주로 달아요: `문장.[^1]` 그리고 맨 아래 `[^1]: 기관명 또는 저자, 「제목」, 연도, 주소, 확인일 YYYY-MM-DD.`
- 숫자, 보호 등급, 규제는 FAO, IUCN, 지역수산관리기구, 해양수산부, 국립수산과학원 같은 공식 출처로만 써요.
- 단위는 cm, kg, t, ℃를 써요. 통계에는 기준 연도를 붙여요.

## 배포하기

`main` 브랜치에 푸시하면 GitHub Actions(`.github/workflows/deploy.yml`)가 사이트를 빌드해서 GitHub Pages에 올려요.

처음 한 번만 설정이 필요해요.

1. GitHub 저장소의 **Settings → Pages**에서 **Source**를 **GitHub Actions**로 바꿔요.
2. 사이트 주소는 https://ktg0811.github.io/tunapedia/ 예요. 주소가 바뀌면 `mkdocs.yml`의 `site_url`도 바꿔요.

배포 상태는 저장소의 **Actions** 탭에서 볼 수 있어요.
