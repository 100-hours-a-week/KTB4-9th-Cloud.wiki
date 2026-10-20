<hr>
<ul>
<li>staging 반영 후보는 <code>stage</code> 브랜치를 대상으로 하는 Pull Request로 검증한다.</li>
<li>CI는 PR의 head commit SHA를 기준</li>
<li>CD는 PR이 실제로 merge된 경우에만 동일한 head SHA 배포</li>
<li>AWS Access Key를 GitHub에 저장하지 않고 GitHub OIDC로 단기 자격 증명을 발급</li>
<li>CI와 CD의 AWS 역할 및 GitHub Environment를 분리</li>
<li>애플리케이션 런타임 비밀값은 GitHub Actions가 아니라 ECS Task Definition과 AWS Secrets Manager에서 주입</li>
</ul>
<h2 id="-1-"><strong>1. 브랜치 전략 수정</strong></h2>
<pre><code>feature 브랜치<span class="hljs-function"> -&gt;</span> dev<span class="hljs-function"><span class="hljs-params">(v1)</span> -&gt;</span> stage<span class="hljs-function"><span class="hljs-params">(v2)</span> -&gt;</span> prod(v3 - 추후 진행)
</code></pre><h3 id="2-">2. 전체 파이프라인 구조</h3>
<img width="1548" height="374" alt="스크린샷 2026-10-20 오전 9 33 19" src="https://github.com/user-attachments/assets/93d55735-c0e1-4b43-9b3b-6934d108ff26" />

<h3 id="-3-"><strong>3. CI/CD 트리거</strong></h3>
<table>
<thead>
<tr>
<th>구분</th>
<th>트리거</th>
<th>실행 조건</th>
<th>식별자</th>
<th>산출물</th>
</tr>
</thead>
<tbody>
<tr>
<td>BE CI</td>
<td><code>pull_request</code> → <code>stage</code></td>
<td><code>opened</code>, <code>synchronize</code>, <code>reopened</code></td>
<td>PR head SHA</td>
<td><code>cosmos-v2/spring:&lt;SHA&gt;</code> ECR 이미지</td>
</tr>
<tr>
<td>BE CD</td>
<td><code>pull_request</code> → <code>stage</code></td>
<td><code>closed</code>이면서 <code>merged == true</code></td>
<td>PR head SHA</td>
<td>새 ECS Task Definition revision</td>
</tr>
<tr>
<td>AI CI</td>
<td><code>pull_request</code> → <code>stage</code></td>
<td><code>opened</code>, <code>synchronize</code>, <code>reopened</code></td>
<td>PR head SHA</td>
<td><code>cosmos-v2/fastapi:&lt;SHA&gt;</code> ECR 이미지</td>
</tr>
<tr>
<td>AI CD</td>
<td><code>pull_request</code> → <code>stage</code></td>
<td><code>closed</code>이면서 <code>merged == true</code></td>
<td>PR head SHA</td>
<td>새 ECS Task Definition revision</td>
</tr>
<tr>
<td>FE CI</td>
<td><code>pull_request</code> → <code>stage</code></td>
<td><code>opened</code>, <code>synchronize</code>, <code>reopened</code></td>
<td>PR head SHA</td>
<td><code>frontend-stage-&lt;SHA&gt;</code> GitHub Artifact</td>
</tr>
<tr>
<td>FE CD</td>
<td><code>pull_request</code> → <code>stage</code></td>
<td><code>closed</code>이면서 <code>merged == true</code></td>
<td>PR head SHA</td>
<td>S3 정적 파일 및 CloudFront invalidation</td>
</tr>
</tbody>
</table>
<h3 id="4-">4. 공통 적용</h3>
<h4 id="-4-1-"><strong>4.1 동시 실행 제어</strong></h4>
<p>CI는 PR 번호별 concurrency group을 사용하며 새로운 commit이 push되면 이전 CI를 취소한다.</p>
<pre><code>BE: backend-stage-<span class="hljs-keyword">ci</span>-<span class="hljs-keyword">pr</span>-&lt;<span class="hljs-keyword">PR</span> 번호&gt;
AI: ai-stage-<span class="hljs-keyword">ci</span>-<span class="hljs-keyword">pr</span>-&lt;<span class="hljs-keyword">PR</span> 번호&gt;
FE: frontend-stage-<span class="hljs-keyword">ci</span>-<span class="hljs-keyword">pr</span>-&lt;<span class="hljs-keyword">PR</span> 번호&gt;
</code></pre><h4 id="-4-2-timeout-"><strong>4.2 timeout</strong></h4>
<table>
<thead>
<tr>
<th>Pipeline</th>
<th>제한 시간</th>
</tr>
</thead>
<tbody>
<tr>
<td>BE CI</td>
<td>15분</td>
</tr>
<tr>
<td>AI CI</td>
<td>10분</td>
</tr>
<tr>
<td>FE CI</td>
<td>10분</td>
</tr>
<tr>
<td>BE/AI/FE CD</td>
<td>15분</td>
</tr>
</tbody>
</table>
<h3 id="-5-be-ai-"><strong>5. BE, AI 파이프라인</strong></h3>
<h4 id="-5-1-ci-spring-"><strong>5.1 CI: Spring 이미지 생성</strong></h4>
<ol>
<li><code>stage</code> 대상 PR의 head SHA를 체크아웃</li>
<li>GitHub OIDC로 Spring CI Role을 적용</li>
<li><code>cosmos-v2/spring:&lt;PR_HEAD_SHA&gt;</code>가 ECR에 이미 존재하는지 확인</li>
<li>이미지가 없다면 repository의 <code>dockerfile</code>로 <code>docker build --pull</code>을 실행</li>
<li>SHA tag 이미지를 ECR에 push</li>
</ol>
<p>이미 동일 SHA 이미지가 있으면 다시 빌드하거나 push하지 않도록 함. 같은 commit에 대한 CI 재실행 비용을 줄이면서 아티팩트 유지</p>
<h4 id="-5-2-cd-spring-fastapi-ecs-"><strong>5.2 CD: Spring, FastAPI ECS 롤링 배포</strong></h4>
<p>배포 대상은 다음과 같다.</p>
<table>
<thead>
<tr>
<th>항목</th>
<th>값</th>
</tr>
</thead>
<tbody>
<tr>
<td>ECS cluster</td>
<td><code>cosmos-v2-stage-cluster</code></td>
</tr>
<tr>
<td>ECS service</td>
<td><code>cosmos-v2-stage-spring</code></td>
</tr>
<tr>
<td>Task Definition</td>
<td><code>cosmos-v2-stage-spring</code></td>
</tr>
<tr>
<td>Container name</td>
<td><code>spring</code></td>
</tr>
<tr>
<td>ECR repository</td>
<td><code>cosmos-v2/spring</code></td>
</tr>
<tr>
<td>Smoke check</td>
<td><code>https://stage-be.cosmoscode.site/api/actuator/health</code></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>항목</th>
<th>값</th>
</tr>
</thead>
<tbody>
<tr>
<td>ECS cluster</td>
<td><code>cosmos-v2-stage-cluster</code></td>
</tr>
<tr>
<td>ECS service</td>
<td><code>cosmos-v2-stage-fastapi</code></td>
</tr>
<tr>
<td>Task Definition family</td>
<td><code>cosmos-v2-stage-fastapi</code></td>
</tr>
<tr>
<td>Container name</td>
<td><code>fastapi</code></td>
</tr>
<tr>
<td>ECR repository</td>
<td><code>cosmos-v2/fastapi</code></td>
</tr>
<tr>
<td>Smoke check</td>
<td><code>https://stage-ai.cosmoscode.site/health</code></td>
</tr>
</tbody>
</table>
<p><code>.github/scripts/deploy-ecs-image.sh</code>는 다음 순서로 동작한다.</p>
<ol>
<li>Git SHA 형식을 검증</li>
<li>ECR tag를 조회해 <code>sha256</code> digest를 얻도록함</li>
<li>현재 Task Definition JSON을 조회</li>
<li><code>spring</code> container의 image만 <code>&lt;repository&gt;@sha256:&lt;digest&gt;</code> 형태로 교체</li>
<li>새 Task Definition revision을 등록</li>
<li>ECS service가 새 revision을 사용하도록 <code>UpdateService</code>를 호출</li>
<li><code>aws ecs wait services-stable</code>로 안정화될 때까지 기다림</li>
<li>안정화 후 외부 health endpoint를 통해 체크</li>
</ol>
<h3 id="-6-fe-"><strong>6. FE 파이프라인</strong></h3>
<h4 id="-6-1-ci-artifact-"><strong>6.1 CI: 환경별 정적 artifact 생성</strong></h4>
<ol>
<li>PR head SHA를 checkout</li>
<li><code>staging-ci</code> Environment의 Vite 변수를 검증</li>
<li>Node.js 20과 npm cache를 설정</li>
<li><code>npm ci</code>로 lock file 기준 의존성을 설치</li>
<li><code>npm run build</code>로 <code>dist/</code>를 생성</li>
<li><code>frontend-stage-&lt;PR_HEAD_SHA&gt;</code> 이름으로 artifact를 업로드</li>
</ol>
<p>Artifact 보존 기간은 30일로 설정</p>
<h3 id="-6-2-s3-cloudfront-"><strong>6.2 S3 및 CloudFront 배포</strong></h3>
<table>
<thead>
<tr>
<th>단계</th>
<th>동작</th>
<th>Cache-Control</th>
</tr>
</thead>
<tbody>
<tr>
<td>정적 asset</td>
<td><code>dist/</code>에서 <code>index.html</code>을 제외하고 S3 sync</td>
<td><code>public,max-age=31536000,immutable</code></td>
</tr>
<tr>
<td>HTML entrypoint</td>
<td><code>index.html</code> 별도 업로드</td>
<td><code>no-cache,no-store,must-revalidate</code></td>
</tr>
<tr>
<td>CDN 갱신</td>
<td><code>/index.html</code> invalidation 생성 후 완료 대기</td>
<td>해당 없음</td>
</tr>
<tr>
<td>검증</td>
<td>frontend URL에 HTTP smoke check</td>
<td>해당 없음</td>
</tr>
</tbody>
</table>
<p>CloudFront 라우팅</p>
<ul>
<li>기본 경로: S3 frontend</li>
<li><code>/api/*</code>: ALB, cache disabled</li>
<li><code>/auth/*</code>: ALB, cache disabled</li>
<li><code>/index.html</code>: S3, cache disabled</li>
<li>확장자가 없는 SPA 경로: CloudFront Function이 <code>/index.html</code>로 rewrite</li>
</ul>