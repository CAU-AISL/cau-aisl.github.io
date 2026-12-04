# AISL 홈페이지 업데이트 및 미리보기

## GitHub에서 내용 추가·수정하기

1. [연구실 저장소](https://github.com/CAU-AISL/cau-aisl.github.io/tree/gh-pages)에서 브랜치가 `gh-pages`인지 확인합니다.
2. 기존 내용을 고칠 때는 아래 표의 파일을 열고 연필 아이콘을 누릅니다. 새 글이나 구성원은 같은 폴더의 기존 파일을 복사한 뒤 **Add file → Create new file**에서 새 이름으로 작성합니다. 사진은 해당 이미지 폴더에서 **Add file → Upload files**로 올립니다.
3. **Commit changes**로 저장합니다. 별도 브랜치에서 작업했다면 변경 사항을 `gh-pages`에 병합합니다. 저장소의 **Actions → Deploy Jekyll site to Pages**가 성공하면 홈페이지에서 확인할 수 있습니다. 웹에서 편집할 때는 로컬 Ruby 설치가 필요 없습니다.

| 메뉴 | 수정할 파일 | 추가·수정 방법 |
|---|---|---|
| People → Professor | [교수님 이력](pages/people.md), [프로필 상단](%5Flayouts/people.html) | 학력·경력·학회 활동은 이력 파일에서 수정합니다. 이름·소속·직위·이메일은 프로필 상단에서 수정합니다. 사진은 `assets/img/professor.jpeg`입니다. |
| People → Member | [재학생 폴더](_people/) | 한 사람당 파일 한 개입니다. 기존 파일을 복사해 이름·이력·연구 관심사·연락처를 바꿉니다. `categories: people`을 유지하고 대학원생은 `tags: [Graduate]`, 학부생은 `tags: [Undergraduate]`로 지정합니다. 사진은 `assets/img/People/`에 올리고 `image: People/파일명.jpg`로 연결합니다. |
| People → Alumni | [졸업생 폴더](_alumni/) | 졸업생 파일을 복사해 졸업일·학위·진로·논문을 기입합니다. 재학생이 졸업하면 해당 파일을 이 폴더로 옮기고 `tags: [Alumni]`로 바꾸면 재학생 목록에서도 빠집니다. |
| Research | [연구 분야 목록](pages/research.md) | 연구 분야를 추가할 때는 `- id:`로 시작하는 블록 전체를 복사하고 고유한 ID, 제목, 이미지 경로·설명, 세부 주제를 바꿉니다. 한 분야에 세부 주제만 추가할 때는 `topics` 아래의 `title`·`description` 한 쌍을 복사합니다. 첫 화면의 연구 카드는 별도로 [홈 레이아웃](_layouts/home.html)에서 수정합니다. |
| Project | [과제 목록](pages/project.md) | 진행 과제는 `Ongoing Projects`, 종료 과제는 `Past Project Lists`의 `projects` 아래에 추가합니다. 기존 과제 한 건을 복사해 `agency`(기관 약칭), `sponsor`(지원기관·사업), `title`(과제명), `period`(기간)를 바꿉니다. 종료 시 해당 항목을 아래 그룹으로 옮깁니다. |
| Publication → Journal | [저널 원본](pages/journal.md) | 국제·국내 저널의 해당 제목 아래에 기존 서지 형식으로 `1.` 항목을 추가합니다. 논문 제목의 따옴표와 DOI 표기를 기존 항목처럼 쓰면 화면에서 제목과 DOI가 구분됩니다. |
| Publication → Conference Papers | [학회 논문 원본](pages/conference.md) | 국제·국내 학회 중 해당 제목 아래에 기존 형식으로 `1.` 항목을 추가합니다. |
| Publication → Journal (arXiv·준비 중) | [논문 원본](pages/journal.md) | `### Papers in ArXiv` 또는 `### Papers in Preparation` 아래에 추가합니다. Journal의 카테고리에서 각각 선택할 수 있습니다. |
| Publication → Patent | [특허 원본](pages/patent.md) | `### Patent` 아래에 `1. 발명자, 특허명(번호), 연도` 형식으로 추가합니다. |
| Board | [공지·갤러리 편집 목차](pages/board.md) | 글 제목을 눌러 수정합니다. 새 글은 파일명과 permalink를 함께 바꿉니다. |
| Board → Notice | [공지 폴더](pages/board/notice/) | 기존 공지를 복사해 새 파일명으로 저장하고 제목·작성자·날짜·본문을 수정합니다. 날짜는 `YYYY-MM-DD`, 레이아웃은 `boarddetail`입니다. 상단 고정 공지에는 `sticky: true`를 넣습니다. |
| Board → Gallery | [갤러리 글](pages/board/gallery/), [사진 폴더](assets/img/Gallery/) | 사진 폴더에 행사별 폴더를 만들어 사진을 올립니다. 기존 갤러리 글을 복사해 제목·날짜·작성자를 수정합니다. 상단의 `img`에는 `행사폴더/대표사진.jpg`, 본문의 각 사진에는 `/assets/img/Gallery/행사폴더/사진.jpg`를 입력합니다. |
| Contact | [연락처·지도](pages/contact.md) | 주소·전화·이메일을 수정합니다. 전화와 이메일은 표시 문구와 링크(`tel:`, `mailto:`)를 함께 바꿉니다. 위치를 옮기면 지도 `iframe`의 `src`와 **Open in Google Maps** 링크를 함께 바꿉니다. 홈의 연락처와 하단 이메일도 변경할 때는 [홈 레이아웃](_layouts/home.html)과 [푸터](_includes/home-footer.html)를 확인합니다. |

저널·학회·공지·갤러리·구성원은 기존 파일과 형식으로 업데이트합니다. 특허는 전용 파일 `pages/patent.md`에 기존 형식으로 추가합니다. Research와 Project의 목록은 각 페이지의 Markdown 파일 상단에서 관리합니다. YAML 항목을 복사할 때는 들여쓰기를 유지하고, 이미지 경로는 실제 파일명과 확장자의 대소문자까지 맞춥니다.

## 내 컴퓨터에서 전체 홈페이지 미리보기

이 저장소는 [Jekyll](https://jekyllrb.com/)로 만들어진 GitHub Pages 홈페이지입니다.
`.md` 파일을 수정한 뒤 실제 사이트가 어떻게 보이는지 내 컴퓨터에서 미리 확인하려면
아래 과정을 따라 로컬 서버를 띄우면 됩니다. Jekyll을 잘 몰라도 따라할 수 있도록 정리했습니다.

## 1. 필요한 프로그램 (최초 1회만 설치)

- **Git**: 저장소를 받아오고(clone) 변경 사항을 올리기(push) 위해 필요합니다.
- **Ruby**: Jekyll은 Ruby로 만들어진 프로그램입니다.
  - macOS에 기본 내장된 Ruby는 버전이 너무 오래되어 이 저장소의 `Gemfile.lock`과 맞지 않습니다.
    [Homebrew](https://brew.sh/)로 새 Ruby를 설치하세요.

    ```bash
    brew install ruby
    ```
- **Windows**:
  - [RubyInstaller](https://rubyinstaller.org/downloads/)에서 **Ruby+Devkit** 버전(권장: WITH DEVKIT)을 설치하세요.
    설치 마지막 단계의 `ridk install` 창이 뜨면 **1, 3 (MSYS2 base + MSYS2 and MINGW development toolchain)** 을 선택해 Enter를 누릅니다.
    (일부 gem을 컴파일하는 데 필요합니다. 터미널에서 `winget install RubyInstallerTeam.RubyWithDevKit.3.3` 으로도 설치할 수 있습니다.)
    설치가 끝나면 **터미널을 새로 열어야** `ruby`, `gem` 명령이 인식됩니다.
- **Bundler**: Ruby용 패키지(gem) 관리 도구로, Ruby와 함께 설치됩니다.

## 2. 저장소 준비 (최초 1회만)

```bash
git clone https://github.com/cau-aisl/cau-aisl.github.io.git
cd cau-aisl.github.io
```

이미 클론되어 있다면 폴더로 이동만 하면 됩니다.

## 3. 실행 방법

### macOS

터미널(Terminal)을 열고 아래 명령어를 순서대로 입력합니다.

```bash
cd 경로/cau-aisl.github.io          # 저장소 폴더로 이동
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"   # Homebrew Ruby 사용
export RUBYOPT="-rbigdecimal"        # 최신 Ruby에서 bigdecimal 오류 방지
bundle install                       # 필요한 패키지 설치 (처음 실행할 때 또는 Gemfile이 바뀌었을 때)
bundle exec jekyll serve              # 로컬 서버 실행
```

매번 `export ...`를 입력하기 귀찮다면, `~/.zshrc`에 추가해두면 새 터미널을 열 때마다 자동으로 적용됩니다.

```bash
echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc
echo 'export RUBYOPT="-rbigdecimal"' >> ~/.zshrc
```

### Windows

PowerShell 또는 명령 프롬프트(cmd)를 열고 아래 순서대로 실행합니다.
먼저 Ruby가 제대로 설치되었는지 확인합니다.

```powershell
ruby -v        # 버전이 출력되어야 합니다
gem -v
bundle -v
```

버전이 출력되면 저장소 폴더로 이동해 실행합니다.

```powershell
cd 경로\cau-aisl.github.io         # 저장소 폴더로 이동 (다른 드라이브면 먼저 D: 처럼 드라이브 변경)
gem install bundler                  # 최초 1회 (bundle 명령이 없을 때)
bundle install                       # 필요한 패키지 설치 (처음 실행할 때 또는 Gemfile이 바뀌었을 때)
bundle exec jekyll serve             # 로컬 서버 실행
```

> Ruby 3.0 이상에서 `cannot load such file -- webrick` 오류가 나면 `bundle add webrick` 후 다시 실행하세요.
> `bigdecimal` 오류가 나면 아래 "자주 발생하는 오류"를 참고하세요.

### 실행 후

터미널에 다음과 같은 메시지가 보이면 정상적으로 실행된 것입니다.

```text
Server address: http://127.0.0.1:4000/
Server running... press ctrl-c to stop.
```

브라우저에서 **<http://localhost:4000>** 으로 접속하면 수정한 내용이 반영된 홈페이지를 바로 확인할 수 있습니다.
`.md` 파일을 저장할 때마다 자동으로 다시 빌드되므로, 브라우저를 새로고침만 하면 됩니다.

서버를 끄려면 터미널에서 `Ctrl + C`를 누릅니다.

## 4. 자주 발생하는 오류

- **`cannot load such file -- bigdecimal` 오류**
  최신 Ruby(3.4 이상)에서는 `bigdecimal`이 기본 포함되지 않아 발생합니다. 위 macOS 실행 방법에 있는 `export RUBYOPT="-rbigdecimal"`을 빠뜨렸는지 확인하세요. 그래도 안 되면 gem이 설치되어 있는지 확인합니다.

  ```bash
  gem install bigdecimal
  ```

  Windows(PowerShell)에서는 `export` 대신 아래와 같이 설정합니다. 현재 창에서만 적용됩니다.

  ```powershell
  $env:RUBYOPT = "-rbigdecimal"
  ```

  cmd에서는 `set RUBYOPT=-rbigdecimal` 입니다.

- **Windows: `'ruby'`, `'bundle'` 이(가) 인식되지 않습니다 / `command not found`**
  Ruby 설치 후 터미널을 새로 열지 않았거나 PATH에 등록되지 않은 경우입니다.
  터미널을 모두 닫고 새로 연 뒤 `ruby -v`로 확인하세요. 그래도 안 되면 RubyInstaller를 다시 설치하면서 *Add Ruby executables to your PATH* 를 체크합니다.

- **Windows: `Gem::Ext::BuildError` / `ERROR: Failed to build gem native extension`**
  C 컴파일러(Devkit)가 없어서 발생합니다. 관리자 권한이 아닌 일반 터미널에서 `ridk install`을 실행해 1, 3번을 설치한 뒤 `bundle install`을 다시 실행하세요.

- **Windows: PowerShell에서 `이 시스템에서 스크립트를 실행할 수 없으므로...` (실행 정책) 오류**
  `bundle.ps1` 등을 실행하지 못하는 경우입니다. 아래 명령으로 현재 사용자에 한해 허용하거나, 대신 cmd를 사용하세요.

  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
  ```

- **Windows: 한글 경로/문자 깨짐, 또는 `invalid byte sequence` 오류**
  저장소 경로에 한글·공백이 있으면 문제가 생길 수 있습니다. 가능하면 `C:\Git\cau-aisl.github.io` 처럼 영문 경로에 클론하세요.
  파일은 UTF-8로 저장해야 합니다.

- **`Address already in use` 오류 (포트 4000이 이미 사용 중)**
  이미 다른 터미널/프로세스에서 미리보기 서버가 실행 중인 경우입니다.
  - 기존에 띄워둔 서버가 있다면 그냥 브라우저에서 `http://localhost:4000`으로 접속해도 됩니다.
  - 새로 띄우고 싶다면 기존 프로세스를 종료한 뒤 다시 실행하세요. 서버를 띄운 터미널 창이 남아있다면 그 창에서 `Ctrl + C`를 누르면 됩니다.
  - 서버를 띄운 터미널 창을 닫아버렸거나 어떤 프로세스가 포트를 쓰고 있는지 모를 때는, 새 터미널에서 아래처럼 확인 후 종료할 수 있습니다.

    ```bash
    lsof -i :4000        # 포트 4000을 사용 중인 프로세스 확인 (PID 열 확인)
    kill <PID>           # 위에서 확인한 PID로 종료 (예: kill 7367)
    ```

    Windows(PowerShell)에서는 다음과 같이 합니다.

    ```powershell
    netstat -ano | findstr :4000     # 마지막 열이 PID
    taskkill /PID <PID> /F           # 해당 PID 강제 종료 (예: taskkill /PID 7367 /F)
    ```

  - macOS에서 그래도 안 끝나면 강제로 종료합니다: `kill -9 <PID>`
  - 굳이 끄지 않고 다른 포트로 새로 띄우려면: `bundle exec jekyll serve --port 4001`

- **`Could not find 'bundler' (x.x.x) required by your Gemfile.lock` 오류**
  설치된 Bundler 버전이 `Gemfile.lock`에 적힌 버전과 다른 경우입니다. Ruby를 최신 버전(Homebrew 등)으로 설치하면 함께 해결되는 경우가 많습니다. Windows에서는 `gem install bundler`로 최신 Bundler를 설치하거나, 오류 메시지에 나온 버전을 `gem install bundler -v x.x.x`로 설치하세요.

## 5. 변경 사항 반영 (배포)

로컬 미리보기는 내 컴퓨터에서만 보이는 화면입니다. 실제 홈페이지(`https://cau-aisl.github.io`)에 반영하려면
변경한 파일을 커밋한 뒤 `gh-pages` 브랜치에 push 해야 합니다.

```bash
git add .
git commit -m "변경 내용 설명"
git push
```

push 후 GitHub Pages가 자동으로 다시 빌드되며, 보통 1~2분 내에 실제 사이트에 반영됩니다.
