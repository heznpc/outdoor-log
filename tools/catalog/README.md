# 장소 데이터

`iOS/Resources/catalog.json`은 카탈로그 형식 1의 전체 목록입니다. 서버나 API 키 없이 검색하며 추가 지역을 같은 형식으로 수입할 수 있습니다. 데이터 서버는 기본 설정되어 있지 않습니다.

## 포함 자료와 한계

- 김해시 야외운동기구 현황: [공공데이터포털 15104705](https://www.data.go.kr/data/15104705/fileData.do)의 2026-09-18 기준 CSV를 2026-10-22에 직접 내려받았습니다. 521행에 시설명·주소·기구 목록·수량을 포함합니다. 포털 원문은 CP949이며 `sources/gimhae-outdoor-equipment.csv`에 보존했습니다. 좌표는 시설 대표 위치이며 개별 기구 위치는 아닙니다.
- 무안군 공원: 기존 프로젝트에서 보존한 2026-09-13 수집본 21행을 `sources/muan-parks.json`으로 복사했습니다. 자료 기준일은 2026-07-28입니다. 공원 대표좌표와 시설 분류만 있고 개별 운동기구 종류·수량은 미확인입니다. 특이한 행정구역 주소 표기는 원자료대로 보존했으며 최신성은 재확인하지 않았습니다.
- 전체 542곳 중 29곳은 유효한 위경도가 없어 지도와 거리 계산에서 제외하지만 이름·주소·기구 검색에는 남깁니다. 지도가 많을 때는 현재 정렬의 첫 100곳만 표시하고 전체 검색 수·표시 수·좌표 없는 수를 명시합니다.
- 시설 ID가 없는 김해 자료는 시설명·주소·지역·행정동의 SHA-256 일부로 식별합니다. 같은 식별 조합이 반복된 한 행은 순서 접미사로 구분합니다. 이름·주소 정정이나 중복행 순서 변경 시 즐겨찾기와 기록의 장소 연결이 자동으로 이어진다고 보장할 수 없습니다. 개인 기록의 장소 이름은 별도로 보존합니다.
- 현재 작동 상태, 철거, 운영시간, 이용요금, 무장애 접근성, 현장 좌표 정밀도는 검증되지 않았습니다. 김해와 무안만 포함한 현재 수집 범위를 전국 완전 목록으로 표현하지 않습니다.

원본 다운로드 주소, 수집 날짜, SHA-256, 행 수는 `sources/provenance.json`에 기록했습니다. 공개 목록에는 개인 사용자 정보가 없습니다.

## 변환

`normalize.py`는 Python 표준 라이브러리만 사용합니다. HTTP 호출과 주소 지오코딩을 하지 않으며 누락 좌표를 임의 생성하지 않습니다. CSV 열 이름은 mapping으로 지정합니다. 다른 지역은 별도 mapping에 기관, 출처 URL, 기준일, 수집시각, 이용허락, 지역 코드·이름을 제공하세요. 지역이 여러 개인 CSV는 `columns.regionCode`와 `columns.regionName`을 각각 지정할 수 있습니다.

```sh
python3 tools/catalog/normalize.py --format csv \
  --input tools/catalog/sources/gimhae-outdoor-equipment.csv --encoding cp949 \
  --config tools/catalog/gimhae.mapping.json --version 2026102202 \
  --generated-at 2026-10-22T00:00:00Z --output /tmp/gimhae.json

python3 tools/catalog/normalize.py --format parks \
  --input tools/catalog/sources/muan-parks.json \
  --config tools/catalog/muan.mapping.json --merge /tmp/gimhae.json \
  --version 2026102202 --generated-at 2026-10-22T00:00:00Z \
  --output /tmp/catalog.json
```

위 명령은 사용 예시입니다. 초기 번들은 별도 파일 생성 작업으로 작성했습니다. 원시 CSV는 앱에 직접 수입하지 않습니다. 앱의 데이터 설정에서 변환한 JSON 전체 목록을 선택합니다. JSON 가져오기는 목록 전체를 교체하므로 기존 지역을 유지하려면 `--merge`로 포함하세요.

기구 목록의 쉼표·세미콜론·줄바꿈은 항목 구분자이며 `철봉(2)`는 수량 2로 읽습니다. 복합기구의 `+`는 이름 일부로 보존합니다. 파싱할 수 없는 수량은 미확인으로 남기며 개별 항목의 합으로 제공 총수량을 덮어쓰지 않습니다. 빈 기구 필드는 미확인입니다. `coordinateQuality`는 출처가 실제로 의미하는 `equipment`, `facility`, `park` 중 지정하고 좌표가 없으면 `unknown`이 됩니다.

## 정적 HTTPS 갱신

실제 호스팅 주소를 임의로 제공하지 않습니다. 운영자가 공개 HTTPS에 카탈로그 pack을 올린 후 아래 manifest를 구성하고 앱의 데이터 설정에 그 주소를 저장할 수 있습니다. `url`은 업로드한 실제 주소로 대체해야 합니다. 모든 pack은 같은 버전을 사용하며 장소 ID가 중복되면 전체 갱신이 거절됩니다.

```json
{
  "schemaVersion": 1,
  "version": 2026102202,
  "generatedAt": "2026-10-22T00:00:00Z",
  "packs": [
    {
      "url": "https://YOUR-HOST/catalog-2026102202.json",
      "byteCount": 12345,
      "sha256": "REPLACE_WITH_64_HEX_CHARACTERS_FROM_NORMALIZER_OUTPUT",
      "placeCount": 542
    }
  ]
}
```

크기·해시·장소 수는 변환 출력 또는 실제 업로드 파일 바이트에서 가져오세요. 예시 숫자는 배포용이 아닙니다. manifest 최대 512 KiB, pack 최대 20 MiB, 전체 최대 60 MiB/250,000곳, pack 최대 100개로 제한합니다. 로컬 JSON도 전체 한도를 적용합니다. 지역별 고정 개수 제한은 없습니다.

다운로드는 HTTPS만 허용하며 HTTP 리디렉션, 사용자명·비밀번호 포함 URL을 거절합니다. 응답을 스트리밍하여 한도 초과를 중단하고 pack SHA-256·스키마·버전·장소 수·출처·좌표를 검증합니다. 해시는 파일 무결성을 확인하며 제공자를 인증하는 전자서명은 아닙니다. URL을 입력할 때 신뢰할 수 있는 제공자를 선택해야 합니다. 수동 갱신 시에만 네트워크를 사용하며 위치·즐겨찾기·운동 기록은 전송하지 않습니다.

새 목록은 검증 후 임시 파일을 통한 원자적 쓰기로 교체합니다. 교체 직전 정상 목록을 `last-good.json`으로 보존합니다. 시작 시 현재 파일 → 이전 정상 파일 → 번들 순으로 복구하고 읽기 실패 원본은 덮어쓰지 않습니다. 구버전 수입·갱신은 거절하지만 명시적인 번들 복원은 허용합니다. 즐겨찾기는 별도로 보존됩니다.
