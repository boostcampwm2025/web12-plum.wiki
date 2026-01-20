<h1>1. 문제 발견</h1>
<h3>증상</h3>
<p>Grafana 대시보드에서 백엔드 애플리케이션의 로그가 표시되지 않았습니다.</p>
<h3>초기 대응</h3>
<p>Loki API를 직접 호출해서 로그 데이터가 실제로 수집되고 있는지 확인하기로 결정했습니다.</p>
<hr>
<h1>2. Loki와 Promtail 로그 수집 아키텍처</h1>
<p>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/bba9bea4-f72f-4643-8dec-f8ba1bee9757" />
</p>
<h3>핵심 컴포넌트</h3>
<ul>
<li><strong>Loki</strong>: 로그 저장소 (모니터링 서버에서 실행)</li>
<li><strong>Promtail</strong>: 로그 수집 에이전트 (백엔드 서버에서 실행, 로그 생성 위치와 동일)</li>
<li><strong>Grafana</strong>: 로그 시각화 도구 (모니터링 서버에서 실행)</li>
</ul>
<h3>왜 Promtail이 백엔드 서버에 있어야 하나?</h3>
<p>Promtail은 <strong>로컬 파일 시스템</strong>의 로그 파일을 읽기 때문에 로그를 생성하는 백엔드 서버에 함께 배포되어야 한다.</p>
<hr>
<h1>3. 문제 진단 - Loki API 확인</h1>
<h3>1. Grafana에서 로그가 안 보임 확인</h3>
<p><strong>첫 번째 체크</strong>: Grafana 대시보드</p>
<p>&lt;aside&gt;</p>
<ul>
<li>Grafana에서 백엔드 로그 쿼리: <code>{job=&quot;plum-backend&quot;}</code></li>
<li>결과: <strong>&quot;No data&quot;</strong> 표시</li>
<li><strong>판단</strong>: ❌ 비정상 - 로그가 표시되어야 함
&lt;/aside&gt;</li>
</ul>
<h3>2. Loki API로 직접 확인 - 로그 데이터 조회</h3>
<p><strong>두 번째 체크</strong>: Loki API를 직접 호출하여 로그가 실제로 저장되어 있는지 확인</p>
<pre><code class="language-bash"># 모니터링 서버에서 실행
CURRENT_TIME=$(date +%s)
START_TIME=$((CURRENT_TIME - 3600))  # 최근 1시간

curl -G -s &quot;&lt;http://localhost:3100/loki/api/v1/query_range&gt;&quot; \\\\
  --data-urlencode 'query={job=~&quot;.+&quot;}' \\\\
  --data-urlencode &quot;start=${START_TIME}000000000&quot; \\\\
  --data-urlencode &quot;end=${CURRENT_TIME}000000000&quot; \\\\
  --data-urlencode &quot;limit=10&quot; | python3 -m json.tool
</code></pre>
<h3>3 API 응답 분석</h3>
<pre><code class="language-json">{
  &quot;status&quot;: &quot;success&quot;,
  &quot;data&quot;: {
    &quot;resultType&quot;: &quot;streams&quot;,
    &quot;result&quot;: [],  // ❌ 빈 배열 - 로그가 없음!
    &quot;stats&quot;: {
      &quot;summary&quot;: {
        &quot;bytesProcessedPerSecond&quot;: 0,
        &quot;linesProcessedPerSecond&quot;: 0,
        &quot;totalBytesProcessed&quot;: 0,
        &quot;totalLinesProcessed&quot;: 0,  // ❌ 처리된 로그 라인 0개
        &quot;execTime&quot;: 0.003835,
        &quot;totalEntriesReturned&quot;: 0  // ❌ 반환된 엔트리 0개
      },
      &quot;ingester&quot;: {
        &quot;totalReached&quot;: 3,  // ✅ Loki 인제스터는 정상 작동
        &quot;totalChunksMatched&quot;: 0,
        &quot;totalLinesSent&quot;: 0  // ❌ 전송된 로그 라인 0개
      }
    }
  }
}
</code></pre>
<ol>
<li><code>status: &quot;success&quot;</code> → ✅ 정상 - API 자체는 정상 응답</li>
<li><code>result: []</code> → ❌ 비정상 - 쿼리와 매칭되는 로그 스트림이 없음</li>
<li><code>totalLinesProcessed: 0</code> → ❌ 비정상 - Loki가 처리한 로그가 없음</li>
<li><code>totalEntriesReturned: 0</code> → ❌ 비정상 - 반환할 로그 엔트리가 없음</li>
<li><code>totalReached: 3</code> → ✅ 정상 - Loki 인제스터는 작동 중</li>
</ol>
<p><strong>결론</strong>: Loki 서버 자체는 정상 작동하지만, <strong>로그 데이터가 수집되지 않고 있었다.</strong></p>
<h3>4 Loki 서버 자체 정상 작동 여부 확인</h3>
<p><strong>세 번째 체크</strong>: Loki 서버가 실행 중이고 응답하는지 확인</p>
<p>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/b946f647-1bee-4546-b2dc-205805f5821c" />
</p>
<p>Loki 서버는 실행 중이고 요청을 받을 준비가 됨</p>
<p>Loki API가 정상 응답 중 (라벨 목록은 비어있지만 API 자체는 작동)</p>
<h3>5. 중간 결론</h3>
<ol>
<li><strong>정상 확인된 것</strong></li>
</ol>
<ul>
<li>✅ Loki 서버 프로세스 실행 중</li>
<li>✅ Loki API 응답 정상</li>
</ul>
<ol>
<li><strong>비정상 확인된 것</strong></li>
</ol>
<ul>
<li>❌ 저장된 로그 데이터가 없음 (<code>result: []</code>)</li>
<li>❌ 처리된 로그 라인 0개 (<code>totalLinesProcessed: 0</code>)</li>
</ul>
<p>⇒ Loki까지는 정상이였고 <strong>로그를 수집해서 Loki로 전송하는 Promtail 컴포넌트를 확인해봐야했다.</strong></p>
<hr>
<h1>4. 백엔드 서버 Promtail 확인</h1>
<h3>1. Promtail 컨테이너 상태 확인</h3>
<p><strong>네 번째 체크</strong>: 백엔드 서버의 Promtail 컨테이너가 정상 실행 중인지 확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
docker ps | grep promtail
# 출력
ed4e6de83179   grafana/promtail:3.0.0   &quot;/usr/bin/promtail -…&quot;
  33 minutes ago   Restarting (1) 16 seconds ago   plum-backend-develop-promtail

</code></pre>
<p><strong>상태 분석</strong></p>
<ul>
<li>Status: <code>Restarting (1) 16 seconds ago</code> → ❌ 비정상</li>
<li><strong>판단</strong>: 컨테이너가 시작 → 실패 → 재시작을 계속 반복하고 있음</li>
</ul>
<p><strong>정상적인 상태라면 UP이 떠야한다.</strong></p>
<pre><code class="language-bash">  33 minutes ago   Up 5 minutes   plum-backend-develop-promtail
</code></pre>
<p>왜 재시작하는지 원인을 찾기 위해 <strong>컨테이너 로그를 확인해야 했다.</strong></p>
<h3>2. Promtail 에러 로그 확인</h3>
<p><strong>다섯 번째 체크</strong>: Promtail 컨테이너 로그를 보고 어떤 에러가 발생하는지 확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
docker logs plum-backend-develop-promtail --tail 30
// 출력
Unable to parse config: /etc/promtail/config.yml:
parse &quot;${LOKI_URL:-&lt;http://localhost:3100&gt;}/loki/api/v1/push&quot;:
first path segment in URL cannot contain colon.
Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
</code></pre>
<p><strong>에러 분석</strong></p>
<ul>
<li>에러 유형: 설정 파일 파싱 실패</li>
<li>문제 위치: <code>/etc/promtail/config.yml</code> 파일</li>
<li>문제 내용: <code>${LOKI_URL:-&lt;http://localhost:3100&gt;}/loki/api/v1/push</code> 문자열을 파싱할 수 없음</li>
<li>에러 원인: &quot;URL의 첫 번째 path 세그먼트에 콜론(:)이 있으면 안 됨&quot;</li>
</ul>
<p><strong>판단 :</strong> ❌ 비정상 - Promtail이 설정 파일의 환경변수 문법을 파싱하지 못하고 시작 실패</p>
<h3>3. 중간 결론</h3>
<p><strong>재시작 루프 원인 파악</strong></p>
<pre><code>1. Docker가 Promtail 컨테이너 시작
2. Promtail이 설정 파일(/etc/promtail/config.yml) 읽기 시도
3. &quot;${LOKI_URL:-&lt;http://localhost:3100&gt;}&quot; 파싱 실패
4. Promtail 프로세스 종료 (exit code 1)
5. Docker의 &quot;restart: unless-stopped&quot; 정책에 따라 재시작
6. 다시 1번으로 돌아가서 무한 반복
</code></pre>
<p><strong>다음 단계</strong>: 왜 <code>${LOKI_URL:-&lt;http://localhost:3100&gt;}</code> 문법이 파싱에 실패하는지 분석이 필요했다.</p>
<hr>
<h1>5. 환경변수 파싱 오류 원인 분석</h1>
<h3>1. 문제가 된 설정 파일</h3>
<p><strong>여섯 번째 체크</strong>: 에러에서 언급된 설정 파일 내용 확인</p>
<pre><code class="language-yaml"># apps/backend/promtail.yaml (문제 버전)
clients:
  - url: ${LOKI_URL:-&lt;http://localhost:3100&gt;}/loki/api/v1/push

</code></pre>
<p><strong>문제 구문</strong>: <code>${LOKI_URL:-&lt;http://localhost:3100&gt;}</code></p>
<ul>
<li>이건 <strong>Bash 쉘 문법</strong>으로 LOKI_URL 환경변수가 없으면
기본값 <code>http://localhost:3100</code> 사용한다는걸 의미했다.</li>
</ul>
<h3>2. Promtail의 환경변수 파싱 과정</h3>
<pre><code>1. Promtail 시작 시 설정 파일 읽기
2. -config.expand-env=true 옵션에 따라 환경변수 확장 시도
3. &quot;${LOKI_URL:-&lt;http://localhost:3100&gt;}&quot; 문자열 파싱
4. Promtail의 환경변수 파서가 &quot;:-&quot; 문법을 인식하지 못함
5. 대신 &quot;:&quot; 문자를 **URL scheme delimiter**로 해석 시도
6. &quot;LOKI_URL:**-**http&quot; 부분을 **URL의 첫 번째 세그먼트로** 인식
7. URL 첫 번째 세그먼트에는 콜론-이 올 수 없으므로 파싱 에러 발생

</code></pre>
<h3>3. Promtail의 환경변수 지원 범위</h3>
<p><strong>Promtail이 지원하는 문법</strong></p>
<ul>
<li>✅ <code>${VAR}</code> - 환경변수 확장</li>
<li>✅ <code>${VAR:default}</code> - 일부 버전에서 지원 (<code>:</code> 1개)</li>
<li>❌ <code>${VAR:-default}</code> - <strong>Bash 기본값 문법은 미지원</strong></li>
</ul>
<p><strong>왜 이 문법을 사용했었냐면</strong></p>
<ul>
<li>환경변수가 설정 안 되어 있어도 기본값으로 작동할수 있게하기 위한 의도로 사용했다.</li>
<li>실제 결과: Promtail이 이 문법을 이해하지 못해서 시작 자체가 실패</li>
</ul>
<h3>4. 환경변수 실제 설정 상태 확인</h3>
<p><strong>일곱 번째 체크</strong>: Docker 컨테이너에 환경변수가 실제로 제공되고 있는지 확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
docker inspect plum-backend-develop-promtail | grep -A 5 &quot;Env&quot;
# 출력
&quot;Env&quot;: [
  &quot;NODE_ENV=development&quot;,
  &quot;LOKI_URL=http://211.188.50.8:3100&quot;,  // ✅ 환경변수는 정상 설정됨!
  ...
]

</code></pre>
<p><strong>판단:</strong> ✅ 정상 - Docker Compose에서 환경변수를 제대로 주입했음</p>
<p><strong>중요한 발견</strong></p>
<ul>
<li>환경변수 자체는 정상적으로 설정되어 있음</li>
<li>문제는 <strong>환경변수 파싱 단계</strong>에서 발생</li>
<li><code>${LOKI_URL:-기본값}</code> 문법 자체가 Promtail에서 지원되지 않음</li>
<li>따라서 기본값 문법을 <strong>제거</strong>하고 <code>${LOKI_URL}</code>만 사용해도 됨 (어차피 환경변수가 항상 제공되므로)</li>
</ul>

<p>다시 정리해보자면</p>
<p>&lt;aside&gt;</p>
<p><strong>기본값 문법 자체가 Promtail에서 지원되지 않았다</strong></p>
<ul>
<li>
<p><code>${VAR:-default}</code></p>
<p>→ <strong>bash 문법</strong></p>
</li>
<li>
<p>Promtail</p>
<p>→ <strong>bash 아님</strong></p>
</li>
<li>
<p>Promtail은 그걸</p>
<p>→ <strong>이상한 URL 문자열</strong>로 착각</p>
</li>
<li>
<p>URL 규칙 위반 ( :-이렇게 사용 하는 url?)</p>
<p>→ 에러 발생</p>
</li>
</ul>
<p>&lt;/aside&gt;</p>
<hr>
<h1>6. 해결 시도 - 설정 파일 수정</h1>
<h3>1. 근본 원인 해결 - 파일 수정</h3>
<p><strong>해결 방법</strong>: <code>:-</code> 기본값 문법을 제거하고 순수 환경변수 확장만 사용</p>
<pre><code class="language-yaml"># apps/backend/promtail.yaml (수정 전)
clients:
  - url: ${LOKI_URL:-&lt;http://localhost:3100&gt;}/loki/api/v1/push
# apps/backend/promtail.yaml (수정 후)
clients:
  - url: ${LOKI_URL}/loki/api/v1/push  # ✅ 기본값 문법 제거
</code></pre>
<p>라벨도 수정</p>
<pre><code class="language-yaml"># 수정 전
labels:
  env: ${NODE_ENV:-development}
# 수정 후
labels:
  env: ${NODE_ENV}  # ✅ 기본값 문법 제거
</code></pre>
<h3>2. 기본값 제거해도 안전한 이유</h3>
<p>Docker Compose에서 환경변수를 <strong>필수로</strong> 제공하기 때문이다.</p>
<pre><code class="language-yaml"># docker-compose.develop.yml
promtail:
  environment:
    - LOKI_URL=http://${LOKI_HOST}:3100  # 항상 제공됨
    - NODE_ENV=development  # 항상 제공됨
  command: -config.file=/etc/promtail/config.yml -config.expand-env=true

</code></pre>
<p>따라서 Promtail 설정 파일에서 기본값이 없어도 항상 환경변수가 존재함</p>
<p>이제 수정이 완료되었다.</p>
<p>yml파일의 환경변수인식을 해결 해서 → 정상적으로 파일을 읽어갈수 있게 되었다.</p>
<h3>3. Git 커밋 및 Push</h3>
<pre><code class="language-bash"># 로컬 개발 환경에서
git add apps/backend/promtail.yaml
git commit -m &quot;fix: Promtail 설정에서 기본값 문법 제거&quot;
git push origin chore/#65-trubleshooting-backend-service
</code></pre>
<p>GitHub Actions CD 워크플로우가 트리거되고 배포 완료 대기...</p>
<hr>
<h1>7. 브랜치 불일치 문제 발견</h1>
<p>(merge아닌 pr에서 배포서버로 테스트보내기)</p>
<blockquote>
<p>merge전에 정말 트러블 슈팅이 해결 되었는지 확인을 해야했고,
그래서 배포 트리거와 브랜치의 약간의 설정 수정을 통해서 pr과정에서 배포서버에서 잘 해결되었는지
확인해볼수 있었습니다.</p>
</blockquote>
<h3>1. 배포 후에도 여전히 같은 에러</h3>
<p><strong>일곱 번째 체크</strong>: CD 배포 후 Promtail 에러 로그 재확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
docker logs plum-backend-develop-promtail --tail 20
# 출력 - 여전히 같은 에러!
Unable to parse config: parse &quot;${LOKI_URL:-&lt;http://localhost:3100&gt;}/loki/api/v1/push&quot;

</code></pre>
<p><strong>판단</strong>: ❌ 비정상 - 코드를 수정하고 배포했는데도 에러가 그대로</p>
<h3>2. 서버의 실제 파일 내용 확인</h3>
<p><strong>여덟 번째 체크</strong>: 서버에 있는 실제 파일이 수정되었는지 직접 확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
cat ~/plum/apps/backend/promtail.yaml | grep -A 2 &quot;clients:&quot;
# 출력
clients:
  - url: ${LOKI_URL:-&lt;http://localhost:3100&gt;}/loki/api/v1/push  # ❌ 옛날 버전!

</code></pre>
<p><strong>판단</strong>: ❌ 비정상 - 파일 내용이 수정 전 상태 그대로! 배포가 제대로 안 됨</p>
<p><strong>의문</strong>: 왜 Git push하고 CD 워크플로우가 실행되었는데 파일이 업데이트 안 되었을까?</p>
<h3>3. Git 브랜치 및 커밋 이력 확인</h3>
<p><strong>아홉 번째 체크</strong>: 서버가 어느 브랜치에 있는지, 최신 커밋이 무엇인지 확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
cd ~/plum
git branch
# 출력
* develop

git log --oneline -1
# 출력
b8ac99b (HEAD -&gt; develop, origin/develop) feat: 웹 소켓 게이트웨이 설정 추가 (#63)

</code></pre>
<p><strong>판단</strong>: ❌ 비정상 - 서버가 <strong>develop 브랜치</strong>에 머물러 있음!</p>
<p><strong>근본 원인 발견</strong></p>
<ul>
<li>수정한 파일이 있는 브랜치: <code>chore/#65-trubleshooting-backend-service</code></li>
<li>서버가 checkout한 브랜치: <code>develop</code></li>
<li>결과: 서버는 수정되지 않은 옛날 버전의 파일을 사용 중</li>
</ul>
<h3>4. 왜 브랜치 전환이 안 되었나?</h3>
<p><strong>CD 워크플로우 트리거</strong></p>
<pre><code class="language-yaml"># .github/workflows/cd.yml (당시 설정)
on:
  push:
    branches:
      - develop
      - main
  pull_request:  # 문제의 트리거
    branches:
      - develop
    types: [opened, synchronize, reopened]

</code></pre>
<p><strong>실제 발생한 일</strong>:</p>
<pre><code>1. chore/#65-trubleshooting-backend-service 브랜치에 push
2. 이 브랜치로 develop를 향한 PR이 이미 열려 있음
3. pull_request 이벤트 트리거 → CD 워크플로우 실행
4. 워크플로우가 서버에 SSH 접속
5. git fetch &amp;&amp; git checkout chore/#65-... 시도
   - 하지만 서버의 Git 설정/권한 문제로 실패
   - 또는 워크플로우 스크립트가 develop만 checkout하도록 작성됨
6. 결과: 서버는 develop 브랜치에 그대로 남아있음
7. docker compose restart → 여전히 옛날 파일 사용
</code></pre>
<p><strong>판단</strong>: CD 워크플로우가 실행은 되었지만, <strong>feature 브랜치를 서버에 배포하지 못했다.</strong></p>
<hr>
<h1>8. 최종 해결 - 수동 브랜치 전환</h1>
<h3>1. 수동으로 feature 브랜치 전환</h3>
<p>지금 당장은 test배포를 트리거를 사용하기 보다 merge전에 배포가 되는것이 목표였다.</p>
<p>이후 트리거및 브랜치 임시 테스트의 복구도 필요했고, 불필요하게 pr올렸을때의 배포가 진행되는것에 대한 자동 배포 yml의 수정을 최소화 하기로 했다.</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
cd ~/plum
git fetch  # 원격 브랜치 정보 가져오기
git checkout chore/#65-trubleshooting-backend-service
# 출력
Switched to a new branch 'chore/#65-trubleshooting-backend-service'
Branch 'chore/#65-trubleshooting-backend-service' set up to track remote branch 'chore/#65-trubleshooting-backend-service' from 'origin'.

</code></pre>
<h3>2. 파일 수정 확인</h3>
<p><strong>열 번째 체크</strong>: 브랜치 전환 후 파일이 제대로 수정되었는지 확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
cat ~/plum/apps/backend/promtail.yaml | grep -A 2 &quot;clients:&quot;
# 출력
clients:
  - url: ${LOKI_URL}/loki/api/v1/push  # ✅ 수정된 버전!

</code></pre>
<p><strong>판단</strong>: ✅ 정상 - 기본값 문법이 제거된 버전으로 업데이트됨</p>
<h3>3. Promtail 컨테이너 재시작</h3>
<p>새로운 설정 파일을 적용하기 위해 Promtail 재시작:</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
cd ~/plum
docker compose -f docker-compose.yml -f docker-compose.develop.yml down promtail
docker compose -f docker-compose.yml -f docker-compose.develop.yml up -d promtail

</code></pre>
<h3>4. Promtail 로그 확인 - 드디어 성공!</h3>
<p><strong>열한 번째 체크</strong>: Promtail이 정상 시작되었는지 로그 확인</p>
<pre><code class="language-bash"># 백엔드 서버 (Dev)에서 실행
docker logs plum-backend-develop-promtail --tail 20
# 출력
level=info ts=2026-01-09T12:51:14.132Z caller=promtail.go:133 msg=&quot;Reloading configuration file&quot;
level=info ts=2026-01-09T12:51:14.135Z caller=server.go:322 msg=&quot;server listening on addresses&quot;
level=info ts=2026-01-09T12:51:14.135Z caller=main.go:174 msg=&quot;Starting Promtail&quot;
level=info ts=2026-01-09T12:51:19.133Z caller=filetargetmanager.go:361 msg=&quot;Adding target&quot; key=&quot;/app/logs/nestjs/app-*.log&quot;
level=info ts=2026-01-09T12:51:19.133Z caller=filetarget.go:313 msg=&quot;watching new directory&quot; directory=/app/logs/nestjs
level=info ts=2026-01-09T12:51:19.133Z caller=tailer.go:145 msg=&quot;tail routine: started&quot; path=/app/logs/nestjs/app-2026-01-09.log

</code></pre>
<p><strong>판단</strong>: ✅ 정상 - 에러 메시지가 전혀 없고 정상 동작 로그만 출력됨!</p>
<p><strong>분석</strong></p>
<ol>
<li>&quot;Reloading configuration file&quot; - 설정 파일 파싱 성공</li>
<li>&quot;server listening on addresses&quot; - HTTP 서버 시작 성공</li>
<li>&quot;Starting Promtail&quot; - Promtail 프로세스 시작 성공</li>
<li>&quot;Adding target&quot; - 로그 파일 타겟 추가 성공</li>
<li>&quot;watching new directory&quot; - 로그 디렉토리 감시 시작</li>
<li>“tail routine: started&quot; - 실제 로그 파일 읽기 시작</li>
</ol>
<p><strong>컨테이너 상태 재확인</strong></p>
<p>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/678bf12b-d7b4-4d3f-8e99-032b6e5b55a6" />
</p>
<p><strong>판단</strong>: ✅ 정상 - <code>Up 2 days</code> 상태로 안정적으로 실행 중 (더 이상 <code>Restarting</code>이 아님!)</p>
<h3>5. 백엔드 로그 파일 존재 확인</h3>
<p>Promtail이 읽어야 할 Winston 로그 파일이 실제로 존재하는지 확인</p>
<p>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/b79c5c37-c394-48f8-89c2-ef40cb0e6061" />
</p>
<pre><code class="language-bash"># 백엔드 서버에서 실행
ls -la ~/plum/apps/backend/logs/nestjs/
# 출력
-rw-r--r-- 1 root root 487328 Jan  9 21:46 app-2026-01-09.log  # ✅ 487KB
# 로그 내용 샘플 확인
head -3 ~/plum/apps/backend/logs/nestjs/app-2026-01-09.log
# 출력
{&quot;context&quot;:&quot;ExceptionFilter&quot;,&quot;level&quot;:&quot;warn&quot;,&quot;message&quot;:&quot;[Exception] GET /metrics 404&quot;,&quot;timestamp&quot;:&quot;2026-01-09 00:00:05&quot;}
{&quot;context&quot;:&quot;ExceptionFilter&quot;,&quot;level&quot;:&quot;warn&quot;,&quot;message&quot;:&quot;[Exception] GET /metrics 404&quot;,&quot;timestamp&quot;:&quot;2026-01-09 00:00:20&quot;}
{&quot;context&quot;:&quot;NestApplication&quot;,&quot;level&quot;:&quot;info&quot;,&quot;message&quot;:&quot;Nest application successfully started&quot;,&quot;timestamp&quot;:&quot;2026-01-09 00:01:00&quot;}

</code></pre>
<p><strong>판단</strong>: ✅ 정상 - 로그 파일이 존재하고, JSON 형식으로 정상 기록 중</p>
<hr>
<h1>9. Loki 로그 수집 검증 - 최종 성공</h1>
<h3>1. Loki API로 로그 수집 확인</h3>
<p><strong>열두 번째 체크</strong>: Promtail이 로그를 Loki로 전송했는지 최종 확인</p>
<pre><code class="language-bash"># 약간 대기 (로그 전송 시간)
sleep 10

CURRENT_TIME=$(date +%s)
START_TIME=$((CURRENT_TIME - 600))
curl -G -s &quot;&lt;http://localhost:3100/loki/api/v1/query_range&gt;&quot; \\
  --data-urlencode 'query={job=&quot;plum-backend&quot;}' \\
  --data-urlencode &quot;start=${START_TIME}000000000&quot; \\
  --data-urlencode &quot;end=${CURRENT_TIME}000000000&quot; \\
  --data-urlencode &quot;limit=5&quot; | python3 -c &quot;import sys, json; data = json.load(sys.stdin); print(f'result count: {len(data.get(\\&quot;data\\&quot;, {}).get(\\&quot;result\\&quot;, []))}')&quot;

</code></pre>
<h3>2. 결과 - 드디어 성공했다!!</h3>
<p>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/60180ae4-41b9-44a2-8aa6-bafe71c94066" />
</p>
<ol>
<li><code>status: &quot;success&quot;</code> - API 호출 성공</li>
<li><code>result: [...]</code> - <strong>로그 스트림 배열에 데이터가 있음!</strong> (이전에는 빈 배열 <code>[]</code>)</li>
<li><code>stream.job: &quot;plum-backend&quot;</code> - 맞는 라벨로 수집됨</li>
<li><code>stream.env: &quot;development&quot;</code> - 환경변수도 정상 파싱됨</li>
<li><code>values: [...]</code> - 실제 로그 라인들이 수집됨</li>
<li><code>totalLinesProcessed: 10</code> - 10<strong>개의 로그 라인 처리</strong> (이전에는 0)</li>
<li><code>totalEntriesReturned: 10</code> - 10개 엔트리 반환 (limit=10)</li>
</ol>
<h3>3. 간단한 카운트 확인</h3>
<p>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/3cfeb60b-1d2a-4540-be65-94da2e0e74d2" />
</p>
<h3>4. 문제 해결 전후 비교</h3>

항목 | 해결 전 | 해결 후
-- | -- | --
Promtail 상태 | Restarting ❌ | Up ✅
Promtail 로그 | 파싱 에러 ❌ | 정상 시작 ✅
Loki result | [] ❌ | [{...}] ✅
totalLinesProcessed | 0 ❌ | 10 ✅
result count | 0 ❌ | 1 ✅
Grafana 대시보드 | "No data" ❌ | 로그 표시됨 ✅


<p><strong>로그 수집 파이프라인  복구가 완료 되었다.</strong></p>
<p>Grafana에서도 로그가 정상적으로 전달되었다.</p>
<p>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/001d77fd-be84-49dd-9896-0cbba8d3cd00" />
</p>
<!-- notionvc: 0b6adeba-bcb6-4c6c-8577-8d7f769d3a81 -->