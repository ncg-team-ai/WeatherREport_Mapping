# v9.6 수정 참조 — 메테오 v1.21 정합 (충남·전남광주 내륙 · 예보 통보문 읽기)

2026-12-28 · 대상: `기상통지문_매핑_v9_5.html` (= `index.html`) · **아직 적용하지 않은 수정안**
계기: 메테오 v1.21 에서 적설·강수 지도의 빈 구역을 고쳤다. 같은 통보문을 넣었을 때 이 도구도 같은 구역이 칠해져야 한다.

## 0. 범위

| 메테오 v1.21 수정 | 이 도구 |
|---|---|
| 충남남부내륙 · 전남광주북부내륙 · 전남광주중부내륙 | **옮긴다** — ①② (MG 엔진) |
| (v1.18) 강원·제주 '높은 산지' 사전 4항목 | **옮긴다** — ③ (밀려 있던 것) |
| 적설 범례를 최대치마다 분리 | **옮기지 않는다** — 이 도구에는 값(cm·mm)별 자동 색·범례가 없다 |

엔진만 고치면 구역식 232개는 모두 같아진다. 하지만 통보문을 블록째 붙여 넣으면 여전히 어긋난다. 문장을 자르는 방식이 달라서다 → ④⑤⑥.

지도 데이터와 구역 코드는 바꾸지 말 것.

## 1. 증상과 원인 (v9.5에서 재현함)

| 입력 | v9.5 | 원인 |
|---|---|---|
| `대전.충남남부내륙` | 5 (공주·계룡 빔) | 두 곳의 예보구역 위도가 '중'뿐이라 '남부'에 안 걸림 |
| `전남광주북부내륙` | 0 | 북부 위도를 가진 전남 내륙 구역이 없음 |
| `전남광주중부내륙` | 5 (광주 빔) | 광주내륙에 위도가 없음 |
| `경북북부내륙(27일).북동산지: 1cm 안팎` | 0 | `extractItems`가 괄호 뒤 글자를 새 이름으로 읽음 |

## 2. 수정 (6곳)

### ① MG 엔진 `buildIndex` — 위도 추가
`function buildIndex(zones) {` 바로 위에 추가:
```js
// ★ MG v1.21 — 이름의 위도축만으로는 소속이 모자란 원자에 위도를 더한다.
const ZONE_LAT_ADD = {
  '충남중부내륙': '남',
  '전남중부내륙': '북', '전남동부내륙': '북', '광주내륙': '북중',
};
```
`buildIndex` 안:
```js
// 전
if (ZONE_GEO[z.name] && !p.geo) p.geo = ZONE_GEO[z.name];
// 후
if (ZONE_GEO[z.name] && !p.geo) p.geo = ZONE_GEO[z.name];
      p.latAdd = new Set(ZONE_LAT_ADD[z.name] || '');
```

### ② MG 엔진 `matchB` — 동·서가 없는 질의에만 적용
```js
// 전
if (q.lat.size && ![...q.lat].some(c => b.lat.has(c))) return false;
// 후
if (q.lat.size && ![...q.lat].some(c => b.lat.has(c) || (!q.lon.size && b.latAdd.has(c)))) return false;
```
⚠ `latAdd`를 `lat`에 합치지 말 것. `전남북동부`가 7구역에서 5구역으로 줄어든다.

### ③ `MG_PHRASE_DATA.terms` 끝에 4항목 추가
```json
{"term":"강원 높은 산지","n":12,"codes":["L1020300","L1021920","L1022020","L1022120","L1022220","L1022320","L1022420","L1022520","L1022620","L1022720","L1022820","L1022920"],"mode":"replace"},
{"term":"강원도 높은 산지","n":12,"codes":["L1020300","L1021920","L1022020","L1022120","L1022220","L1022320","L1022420","L1022520","L1022620","L1022720","L1022820","L1022920"],"mode":"replace"},
{"term":"제주도 높은 산지","n":1,"codes":["L1090500"],"mode":"replace"},
{"term":"제주 높은 산지","n":1,"codes":["L1090500"],"mode":"replace"}
```

### ④ 예보 줄 읽기 함수 — `function parseRegions(text){` 바로 위에 추가
```js
/* ═══ v9.6: 예보 통보문('구역식: 값/ 구역식: 값')은 메테오와 같은 단위로 자른다 ═══
   왜: extractItems 는 특보 문장용이라 괄호가 닫힌 뒤의 글자를 새 이름으로 읽는다.
       '경북북부내륙(27일).북동산지' → '.북동산지' 가 버려져 조용히 빠진다.
       구역명이 줄 끝에서 끊긴 경우도 앞뒤가 따로 읽혔다.
   방식: '구역식: 숫자(mm|cm)' 꼴인 조각만 골라, 구역식을 통째로 MG 에 묻는다.
         MG 가 모르면 기존 extractItems 경로로 내려간다. 특보 문장은 이 길을 타지 않는다. */
const FCST_VAL=/^\s*\d+(?:\s*[~∼～]\s*\d+)?\s*(?:mm|cm|㎜|㎝)/;
const FCST_END=/(?:\/|(?:\d\s*(?:mm|cm|㎜|㎝)|안팎|미만|이상)\s*\)?)\s*$/;
function topColon(s){
  let d=0;
  for(let i=0;i<s.length;i++){ const c=s[i];
    if(c==='(') d++; else if(c===')') d=Math.max(0,d-1); else if(c===':'&&d===0) return i; }
  return -1;
}
function joinFcstLines(text){            // 값이 나오기 전에 끊긴 예보 줄을 다음 줄과 잇는다
  const L=String(text).split(/\r?\n/), out=[];
  const isNew=s=>/^\s*(?:[-*○□※•<]|o\s|$)/.test(s);
  const open=s=>(/^\s*-\s*\(/.test(s)||splitSlash(s).some(isFcstPiece)) && !FCST_END.test(s);
  for(let i=0;i<L.length;i++){
    let s=L[i], j=i;
    while(open(s) && j+1<L.length && !isNew(L[j+1]) && j-i<20) s=s.replace(/\s+$/,'')+' '+L[++j].trim();
    if(j>i && splitSlash(s).some(isFcstPiece)){ out.push(s); i=j; } else out.push(L[i]);
  }
  return out.join('\n');
}
function isFcstPiece(p){ const c=topColon(p); return c>=0 && FCST_VAL.test(p.slice(c+1)); }
```

### ⑤ `parseRegions` · `splitBulk`
```js
// parseRegions 첫 줄 — 전
text=joinOpenParens(normNotice(text));
// 후
text=joinFcstLines(joinOpenParens(normNotice(text)));
```
```js
// parseRegions 의 splitSlash 안 — 전
const ci=piece.indexOf(':');
// 후
if(isFcstPiece(piece)){                              // v9.6: 예보 조각은 구역식 통째로
        const spec=piece.slice(0,topColon(piece)).replace(/^\s*\([^()]*\)\s*(?=\S)/,'');   // 앞머리 '(수도권)' 제거
        splitTop(spec).forEach(x=>out.push({kind:'fcst',token:x}));
        return;
      }
      const ci=piece.indexOf(':');
```
```js
// splitBulk — 전
const lines=joinOpenParens(raw).split(
// 후
const lines=joinFcstLines(joinOpenParens(raw)).split(
```

### ⑥ `resolveItem` — 예보 항목은 MG에 통째로 묻기
```js
// 전
if(it.kind==='cities'){
// 후
if(it.kind==='fcst'){                                  // v9.6: MG 에 통째로 묻고, 모르면 기존 경로
    const hit=MG.codes(it.token);
    if(hit.length) return {codes:Array.from(new Set(_withGunwi(it.token,hit))), unmatched:[]};
    extractItems(it.token).forEach(x=>{ const r=resolveItem(x); r.codes.forEach(c=>codes.push(c)); r.unmatched.forEach(u=>unmatched.push(u)); });
  } else if(it.kind==='cities'){
```

## 3. 기준 문구 (2026-12-27 16:30 제12-133호 예상 적설)

```
서울.인천.경기, 서해5도: 2~7cm
강원내륙.산지: 2~7cm
충남서해안: 2~7cm/ 세종.충남북부내륙: 1~5cm/ 대전.충남남부내륙, 충북: 1~3cm
전북: 1~5cm/ 전남광주(남동부 제외): 1~3cm
울릉도.독도: 1~3cm/
경북북부내륙.북동산지.남서내륙, 경북중부내륙(27일), 경남서부내륙: 1cm 안팎
-제주도산지: 5~10cm/ 제주도(산지 제외): 1~5cm
```

| 입력 | v9.5 | 수정 후 |
|---|---|---|
| 위 문구 전체 | 187 | **193** (메테오와 같음) + 못 찾음 0 |
| `대전.충남남부내륙: 1~3cm` | 5 | **7** |
| `세종.충남북부.남부내륙: 1cm 안팎` | 9 | **11** |
| `전남광주북부내륙: 1cm 안팎` | 0 | **12** |
| `전남광주중부내륙: 1~5cm` | 5 | **7** |
| `전남광주북부: 1~3cm` | 3 | **15** |
| `강원 높은 산지(해발고도 1,000m 이상): 5~10cm` | 0 | **12** |
| `경북북부내륙(27일).북동산지: 1cm 안팎` | 0 | **14** |
| `전남북동부` · `대구.경북: 5mm 안팎` · `전남광주통합시` | 7 · 34 · 34 | 동일 |

## 4. 시험 결과 (임시 사본)

- 실제 통보문의 구역식 232개: 메테오와 일치 216 → **232**.
- 예상 강수량·예상 적설 블록 126개를 통째로 붙여 넣음: 메테오와 일치 83 → **117**. 빠진 구역 0.
- 남은 9개는 이 도구가 더 칠한 경우다. 맞추려고 줄이지 말 것.
  - 기상청 원문 표기 문제: 콜론 누락(`울릉도.독도 5mm 안팎`), 전각 숫자(`５mm`). 메테오가 그 조각을 못 읽는다.
  - 메테오가 모르는 표현: `대구.경북남동내륙`, `전북서부(전북서해안 제외)`, `전남광주남서부.동부내륙`.
- 값이 없는 줄 4,829개(통보문 설명·md·구역명)를 v9.5와 비교: 차이 8개. 4개는 '높은 산지' 사전, 4개는 통보문 설명 문장에서 2구역씩 늘어난 것.
- 스크립트 구문 검사 통과. **브라우저 화면은 확인하지 않았다** → 적용 후 기준 문구를 붙여 넣어 확인할 것.

## 5. 적용할 때

- `기상통지문_매핑_v9_5.html`을 복사해 `기상통지문_매핑_v9_6.html`을 만들고, `<title>`·`<h1>`을 v9.6으로 바꾼 뒤 `index.html`과 같은 내용으로 맞춘다. v9.5 파일은 그대로 둔다.
- MG 엔진 머리말과 `version` 문자열을 `AI_METEOGRAPH v1.21`로 바꾼다.
- 군위군 대구 편입(v9.4)은 그대로 둔다. `대구`를 부르면 메테오보다 군위 1구역이 더 칠해질 수 있다.
- 사용법: `* 예상 적설(…)` 블록만 붙여 넣는다. 통보문 전체를 넣으면 설명 문장과 다른 블록의 지역까지 칠해진다.
