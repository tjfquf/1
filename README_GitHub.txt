# 수질·건강 교육 웹사이트 (GitHub Pages)

## 파일 구성
- `index.html`: 학생용 설문 → 교육 → 퀴즈 → 결과 제출
- `admin.html`: 관리자 로그인 → 응답 확인 → CSV 다운로드
- `supabase_setup.sql`: Supabase 데이터베이스 및 접근 권한 설정

## GitHub Pages 배포
1. GitHub에서 새 Repository를 만듭니다.
2. 이 폴더의 세 파일을 저장소 최상위(root)에 업로드합니다.
3. 저장소의 Settings → Pages로 이동합니다.
4. Build and deployment에서 Deploy from a branch를 선택합니다.
5. Branch는 `main`, Folder는 `/(root)`로 선택하고 Save를 누릅니다.
6. 배포가 완료되면 학생용 주소는 `https://깃허브아이디.github.io/저장소이름/` 형태입니다.
7. 관리자 페이지 주소는 학생용 주소 뒤에 `admin.html`을 붙입니다.

## Supabase 연결
두 HTML 파일 안에서 다음 문자열을 찾아 실제 프로젝트 값으로 바꿉니다.
- `YOUR_SUPABASE_PROJECT_URL`
- `YOUR_SUPABASE_ANON_KEY`

Supabase Project Settings → API에서 Project URL과 anon/public key를 확인합니다.
두 파일 모두 같은 값을 넣어야 합니다.

## 데이터베이스와 관리자 권한
1. Supabase SQL Editor에서 `supabase_setup.sql` 전체를 실행합니다.
2. Supabase Authentication에서 관리자 계정을 만듭니다.
3. 생성된 사용자의 UUID를 복사합니다.
4. SQL Editor에서 아래 쿼리를 실행합니다. UUID를 실제 값으로 바꿉니다.

```sql
insert into public.water_health_admins (user_id)
values ('관리자-계정-UUID');
```

## 중요
- GitHub Pages는 정적 파일 호스팅입니다. 응답 저장과 관리자 인증은 Supabase가 담당합니다.
- 브라우저 코드에는 `anon/public` 키만 사용합니다. `service_role` 또는 secret key는 절대 넣지 마세요.
- 현재 페이지는 이름·학번을 받지 않는 익명 설문을 기본으로 합니다.
- GitHub 저장소를 Public으로 만들면 코드가 누구에게나 보입니다. 응답 데이터는 Supabase RLS 정책으로 보호됩니다.
- 실제 배포 후에는 반드시 학생용 제출 → 관리자 조회 → CSV 다운로드 순서로 테스트하세요.
