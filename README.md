# LIQUEUR — Forensic Intelligence Lab

디지털 포렌식 연구자 윤건우(`@Liiiqueur`)의 독립 연구 포트폴리오 정적 배포 패키지입니다.

## Included Files
- `index.html`: 메인 포트폴리오 웹사이트 (인터랙티브 포렌식 콘솔, 연구 아카이브, 타임라인, GitHub API 연동 대시보드 포함)
- `github-profile/README.md`: GitHub 프로필 저장소(`Liiiqueur/Liiiqueur`)용 README 초안
- `.github/workflows/deploy.yml`: GitHub Pages 자동 배포 워크플로우
- `robots.txt`, `sitemap.xml`: SEO 기본 구성
- `DESIGN_SYSTEM.md`: 컬러·타이포·금지 패턴 가이드
- `CONTENT_VERIFICATION_CHECKLIST.md`: 검증 완료 사실 및 `[확인 필요]` 목록

## Local Preview
별도 빌드 도구 없이 브라우저에서 `index.html`을 직접 열거나 로컬 정적 서버로 확인하세요:

```bash
python3 -m http.server 8080
```

## Deploy to GitHub Pages (`liiiqueur.github.io`)
1. `Liiiqueur/liiiqueur.github.io` 저장소 루트에 본 패키지의 파일들을 커밋/푸시합니다.
2. GitHub 저장소 **Settings → Pages → Source**를 `GitHub Actions`로 설정합니다.
3. `main` 브랜치 푸시 시 `.github/workflows/deploy.yml`이 자동 배포합니다.
4. `github-profile/README.md` 내용은 `Liiiqueur/Liiiqueur` 저장소의 `README.md`에 검토 후 반영합니다.

## Security Note
- GitHub Personal Access Token을 클라이언트 코드에 절대 삽입하지 마세요.
- `index.html`은 공개 API(`https://api.github.com/users/Liiiqueur`)만 조회하며 실패 시 검증된 스냅샷으로 자동 폴백합니다.
