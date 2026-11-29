# 장민석 | 싸스케에서 맡은 일
## 싸스케 (SSASUKAE · SSAFY STAR K) — 실시간 화상 노래방

> **친구들과 화상으로 만나 함께 부르고, 카드로 방해하고, AI에게 피드백 받는 실시간 노래방 서비스**

![랜딩 페이지](docs/images/landing.png)

### 프로젝트 개요
- **프로젝트 기간**: 2026.07.15 ~ 2026.08.13 (SSAFY 15기 공통 프로젝트, 6인 팀)
- **담당 역할**: Frontend & AI
- **수상**: SSAFY 15기 공통 프로젝트 **우수상**
- 프로젝트 기간이 끝나 배포 서버는 운영하지 않습니다. 실제 동작은 하단 [동작 시연](#동작-시연) GIF를 보면 됩니다
- **맡은 일**:
  - 브라우저에서 돌아가는 Web Audio 보컬 엔진과 오디오 신호 흐름
  - 화상 노래방 안의 카드 배틀 연출
  - 웹캠 손 제스처로 음정·템포를 바꾸는 기능
  - AI 가창 피드백 기획과 마이페이지 화면

---

## 시스템 구조
> **노란 블록**이 제가 기획하거나 만든 부분입니다.

![시스템 아키텍처](docs/images/architecture.png)

---

## 방 흐름 (시퀀스 다이어그램)
'일반 노래방 모드'와 '수성전(카드 배틀) 모드'의 순서도입니다.

**[일반 노래방 모드 플로우]**
![일반 노래방 모드](docs/images/sequence-diagram/일반-노래방-모드.png)

**[수성전 모드 플로우]**
![수성전 모드](docs/images/sequence-diagram/수성전-모드.png)

---

## 사용 기술

### Frontend
- **Framework & Libraries**: Next.js 16, React 19, TypeScript, Tailwind CSS
- **State & Data**: Zustand 5, TanStack Query 5
- **Real-time & Media**: OpenVidu (WebRTC), `@stomp/stompjs` (WebSocket)
- **Vision**: MediaPipe Hands (웹캠 손 제스처 인식)

### Audio & DSP
- Web Audio API, Tone.js
- SoundTouch AudioWorklet (실시간 템포/피치 시프트)
- RNNoise WASM (노이즈 억제), pitchy (피치 검출)

### AI
- FastAPI, OpenAI API (gpt-5-mini, whisper-1)
- PostgreSQL pgvector (RAG 기반 피드백)

---

## 맡은 일 자세히

### 1. Web Audio로 만든 보컬 엔진 (FE)
브라우저에서도 노래방 마이크처럼 들리도록 오디오 파이프라인을 만들었습니다.
- **노이즈 억제와 에코**: RNNoise(WASM)로 잡음을 지우고, Tone.js 리버브로 마이크 소리에 에코를 입혔습니다.
- **AudioWorklet**: 소리 처리를 메인 스레드에서 떼어 내서 화면이 바쁠 때도 소리가 끊기지 않게 했고, 처리한 소리를 WebRTC 화상 스트림에 그대로 실었습니다.

### 2. 카드 연출과 공연 방 (FE)
- **카드 연출**: 카드가 처음 맞았을 때 뜨는 히트 컷인을 만들고, 발동 카운트다운을 발동 연출과 같은 디자인으로 맞췄습니다.
- **공연 방**: 공연 방 레이아웃을 개편하고, 재입장 때 이전 연결의 늦은 종료 이벤트가 새 스트림을 지우던 문제와 새로고침하면 방 상태가 복구되지 않던 문제를 고쳤습니다.

### 3. 손 제스처로 키·템포 바꾸기 (FE/AI)
키보드나 마우스 없이, 노래를 부르는 도중 손 제스처만으로 키와 템포를 바꿀 수 있게 했습니다.
- **제스처 인식**: MediaPipe Hands로 브라우저에서 바로 손 모양을 읽습니다. 서버를 거치지 않아서 인식부터 소리 반영까지 브라우저 안에서 끝납니다.
- **키·템포 바꾸기**: 읽은 제스처 값을 오디오 엔진에 넘겨, 재생 중인 반주의 키와 템포를 바로 바꿉니다.

### 4. AI 가창 피드백 기획과 마이페이지 (AI/FE)
부른 노래를 분석해 피드백을 주는 AI 기능을 기획하고, 결과를 보는 화면을 만들었습니다.
- **AI 구조 기획**: Whisper(STT)로 받아 적은 가사와 pgvector(RAG)에 쌓은 자료를 엮어 LLM이 피드백을 쓰도록 AI 서버 구조와 프롬프트를 기획했습니다.
- **마이페이지**: 지난 공연 기록, AI 피드백 요약, 능력치 차트를 한 화면에서 보는 반응형 대시보드를 만들었습니다.

---

## 트러블슈팅

### 1. 반주를 줄이면 청자에게 가창자 목소리가 들리지 않던 문제
- **문제**: 공연 중 반주(MR)를 줄이면 청자 쪽에서 가창자 목소리도 함께 사라짐.
- **원인**: 브라우저 기본 마이크의 에코 제거가 이어폰으로 듣는 가창자 자신의 목소리를 에코로 보고 지움.
- **해결**:
  1. 공연 중에만 `replaceTrack()`으로 송출 오디오를 보컬 엔진의 믹스(목소리·에코·MR)로 바꾸고, 공연이 끝나면 원래 마이크로 되돌림.
  2. 송출 비트레이트를 128kbps로 올림.
  3. 재입장 때 publisher가 준비되기 전에 믹스가 사라지던 문제도 함께 고침.

### 2. 반주 키를 바꾸면 목소리까지 변조되던 문제
- **문제**: 프로토타입에서 반주 키를 바꾸면 가창자 목소리도 같이 변조됨.
- **원인**: 반주와 마이크가 한 경로로 묶여 있음.
- **해결**:
  1. 모니터와 송출 경로를 나누고, 키 변경은 반주 경로에만 걸리게 함.
  2. 가창자 모니터 전용 목소리 경로를 따로 두고, RNNoise 노이즈 억제는 송출·채점 경로에만 적용.

### 3. 반주 템포를 올리면 키까지 같이 올라가던 문제 (playbackRate)
- **문제**: 반주 템포를 `playbackRate`로 바꾸면 재생 속도와 함께 음높이도 바뀜.
- **해결**:
  1. 배속으로 바뀐 음높이를 −12 × log₂(배율) 반음만큼 PitchShift로 되돌리고, 사용자가 고른 키 변경 값과 합쳐 한 번에 적용. 합이 0이면 PitchShift를 건너뜀.
  2. 공연 설정을 받을 때 비어 있는 값(undefined·NaN)이 램프 목표가 되어 RangeError가 나던 문제는 마지막 정상값으로 대체하고 템포 하한(1%)을 둬서 막음.
- **이후**: 키와 템포를 함께 바꾸면 소리가 뭉개져, 팀에서 템포 처리를 SoundTouch(WSOLA) 방식으로 바꿈.

---

## 동작 시연

| 기능 | 화면 (GIF) |
| --- | --- |
| **공연 진행 · 실시간 가사 싱크** | ![공연 진행](docs/images/gifs/01_lyrics_sync.gif) |
| **수성전 카드 배틀 (히트 컷인 연출)** | ![카드 배틀](docs/images/gifs/03_card_battle_interaction.gif) |
| **제스처 인식 DSP 제어 · AR 필터** | ![제스처 제어](docs/images/gifs/02_ar_face_filter.gif) |
| **마이페이지 AI 피드백 대시보드** | ![AI 피드백](docs/images/gifs/04_ai_analysis_dashboard.gif) |
| **곡 검색 모달** | ![곡 검색](docs/images/gifs/05_song_search_modal.gif) |
| **마이크·캠 디바이스 설정** | ![디바이스 설정](docs/images/gifs/06_device_settings.gif) |

---

## 결선 발표 자료 (직접 제작)

PowerPoint 모핑 전환으로 132장짜리 결선 발표 자료를 직접 만들었습니다.
아래는 그중 "Redis–MySQL 이중 쓰기 정합성" 부분의 모핑 연출입니다.

![결선 발표 모핑 연출](docs/images/gifs/07_presentation_morph.gif)

- 전체 흐름은 [발표 자료 발췌 PDF (14장)](exec/싸스케_결선발표_발췌.pdf)에서 확인할 수 있습니다.

---

## 코드 일부

### 제스처로 키·템포를 바꾸는 훅 (`useGestureDspControl.ts`)
카메라 앞 손 제스처로 오디오 엔진의 템포와 피치를 바꾸는 커스텀 훅의 일부입니다.
드래그하다가 원음(0) 근처에 오면 0에 붙게(제로 스냅) 해서, 원래 키로 쉽게 돌아올 수 있게 했습니다.

```typescript
export function useGestureDspControl(options: UseGestureDspControlOptions) {
  // ... (초기화 및 생략) ...
  const [grabbedRowIndex, setGrabbedRowIndex] = useState<number | null>(null);
  const dragStartValueRef = useRef(0);

  // 제스처 드래그가 발생할 때 호출되는 핸들러 (MediaPipe 비전 인식 엔진과 연동)
  const handleDrag = useCallback(
    (rowIndex: number, deltaX: number) => {
      const row = rows[rowIndex];
      if (!row) return;

      const raw = dragStartValueRef.current + deltaX / row.dragSensitivity;
      
      // 음정·템포는 0(원음) 근처에서 0에 붙게 해서 원래 키로 돌아오기 쉽게
      const snapped =
        row.snapToZero && raw >= -ZERO_SNAP_RANGE && raw <= ZERO_SNAP_RANGE
          ? 0
          : Math.round(raw);
          
      // 최대/최소 한계치 제한
      const next = Math.min(row.max, Math.max(row.min, snapped));

      if (next === row.read(useStageStore.getState().settings)) return;
      
      // Zustand 및 Web Audio API 기반 오디오 엔진으로 설정값(Event) 실시간 발행
      publishSettings(row.write(next));
    },
    [publishSettings, rows]
  );
  // ... 생략 ...
}
```
