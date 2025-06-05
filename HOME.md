
# 일석2조 Wiki

## 🏢 프로젝트 개요: 칼리(Karly) UI구현 프로젝트  
**팀명**: 일석2조  
**기간**: 2025년 05월 26일(월) ~ 2025년 06월 05일(목)  
**목표**: 디자인 시안을 바탕으로 UI구현 및 반응형 웹사이트 구현

## 👥 팀 구성
| 이름 | 역할 | 담당 페이지 |
|------|------|-------------|
| **정우진** | 팀장 & PL | 메인 페이지, 인덱스 |
| **김민지** | 팀원 | 장바구니, 팝업(후기,문의) 페이지 |
| **김상훈** | 팀원 | 제품상세 페이지 |
| **이성은** | 팀원 | 제품리스트 페이지 |
| **최도형** | 팀원 | 로그인/회원가입 페이지 |

## 🎯 프로젝트 목표
- **모바일 퍼스트** 반응형 웹사이트 구현
- **컴포넌트 기반** 마크업 구조 설계
- **웹 접근성** 고려한 시맨틱 HTML 작성
- **Git Hub** 를 활용한 협업 경험
- 월활한 **커뮤니케이션** 방식 숙달
- **상호 코드 리뷰** 를 통한 코드 품질 향상

## 🛠 기술 스택
- **Markup**: HTML5, CSS3
- **Layout**: Flexbox, Grid
- **Responsive**: Mobile First Design
- **Version Control**: Git, GitHub
- **Collaboration**: Discord, Notion

## 📁 프로젝트 구조
```
💜project-team-2
├──📁 .github                
├──📁 .vscode   
├──🌐 public
│   ├──📁 font 
│   │   ├──📁 woff2 
│   │   └── pretendardvariable.css         
├──📁 src
│   ├──📁 assets                # 이미지, 폰트 등
│   │  ├──📁 images
│   │  └──📁 svg
│   └──📁 common                # 스타일 파일
│      ├── theme.css             
│      └── modern-reset.css                          
│   ├──📁 components             # 컴포넌트 폴더
│   │  ├──📁 atoms               # 원자단위 컴포넌트 폴더
│   │  │   ├──📁 button-login
│   │  │   └──📁 button-product
│   │  ├──📁 index               # 인덱스페이지 컴포넌트 폴더
│   │  │   ├──📁 accordion-components
│   │  │   ├──📁 index-footer
│   │  │   ├──📁 index-header
│   │  │   ├──📁 page-nav
│   │  │   └──📁 team-card
│   │  ├── 📁 molecules          # 분자단위 컴포넌트 폴더
│   │  │   ├──📁 address-info
│   │  │   ├──📁 btn-navi
│   │  │   ├──📁 checkbox
│   │  │   ├──📁 footer-about
│   │  │   ├──📁 footer-certification
│   │  │   ├──📁 footer-copyright
│   │  │   ├──📁 footer-CS
│   │  │   ├──📁 footer-sns
│   │  │   ├──📁 form-row
│   │  │   ├──📁 gnb
│   │  │   ├──📁 header-beaty-link
│   │  │   ├──📁 header-btn-box
│   │  │   ├──📁 header-login
│   │  │   ├──📁 header-logo
│   │  │   ├──📁 header-search-bar
│   │  │   ├──📁 input-review
│   │  │   ├──📁 items-status
│   │  │   ├──📁 list-header
│   │  │   ├──📁 list-nav
│   │  │   ├──📁 lnb
│   │  │   ├──📁 lnb-btn
│   │  │   ├──📁 login-input
│   │  │   ├──📁 order-notice
│   │  │   ├──📁 price-info
│   │  │   ├──📁 radio
│   │  │   ├──📁 recommend-button
│   │  │   ├──📁 review-product
│   │  │   ├──📁 review-title
│   │  │   ├──📁 select-items
│   │  │   ├──📁 site-map
│   │  │   ├──📁 title
│   │  │   └──📁 top-banner
│   │  ├── 📁 organisms          # 분자+원자 조립 컴포넌트 폴더
│   │  │   ├──📁 agreement
│   │  │   ├──📁 cart-components
│   │  │   ├──📁 cart-order-menu
│   │  │   ├──📁 footer
│   │  │   ├──📁 header
│   │  │   ├──📁 main-card
│   │  │   ├──📁 main-sidebar
│   │  │   ├──📁 order-items
│   │  │   ├──📁 popup-inquiry-components
│   │  │   ├──📁 popup-review-components
│   │  │   ├──📁 product-list
│   │  │   ├──📁 products
│   │  │   └──📁 sidemenu
│   │  └──📁 js                 # JavaScript 폴더
│   ├──📁 pages                 # 페이지별 폴더
│   │  ├──📁 main               # 메인 페이지
│   │  │   └── main.html 
│   │  ├──📁 cart               # 장바구니 페이지
│   │  │   └── cart.html
│   │  ├──📁 product-detail     # 제품상세 페이지
│   │  │   ├── product-detail.html
│   │  │   └── product-detail-popup.html
│   │  ├──📁 product-list       # 제품리스트 페이지
│   │  │   └── product-list.html
│   │  ├──📁 login              # 로그인 페이지
│   │  │   └── login.html
│   │  ├──📁 register           # 회원가입 페이지
│   │  │   └── register.html
│   │  └──📁 styles             # 페이지별 스타일(CSS)폴더
│   │  │   ├── cart.css
│   │  │   ├── login.css
│   │  │   ├── main.css
│   │  │   ├── product-detail-component.css
│   │  │   ├── product-list.css
│   │  │   └── register.css
├── .gitignore                   
├── .prettierrc.cjs
├── index.html                   # 메인 인덱스 페이지                   
├── package-lock.json                   
├── package.json                   
├── README.md                     
└── vite.config.js         
```

## 📋 페이지별 진행 상황
- ✅ **메인 페이지** (정우진): 완료
- ✅ **장바구니 페이지** (김민지): 완료
- ✅ **제품상세 페이지** (김상훈): 완료
- ✅ **제품리스트 페이지** (이성은): 완료
- ✅ **로그인/회원가입 페이지** (최도형): 완료

## 🔗 주요 링크
- **배포사이트**: [배포URL](https://1stone2team.netlify.app/)
- **GitHub Repository**: [project-team-2](https://github.com/FRONTENDBOOTCAMP-14th/project-team-2)
- **Notion 문서**: [팀 노션 페이지](링크)
- **피그마 시안**: 컬리(Karly) 디자인
- **Discord**: 실시간 소통 채널

## 📚 Wiki 페이지 목록
- **[Home](Home)** - 프로젝트 개요 (현재 페이지)
- **[스프린트](스프린트)** - 주차별 목표 및 진행 계획
- **[컨벤션](컨벤션)** - 코딩 컨벤션 및 개발 규칙
- **[폴더 구조](폴더-구조)** - 프로젝트 파일 구조 및 규칙
- **[회고](회고)** - 주간/일간 회고 및 개선사항
- **[회의](회의)** - 회의록 및 결정사항 기록