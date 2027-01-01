<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH RUBY TRANSPORT | Dịch Vụ Vận Tải Chuyên Nghiệp Đà Nẵng</title>
  <meta name="description" content="CÔNG TY TNHH RUBY TRANSPORT (rubytransport.com) - Chuyên vận tải Bắc Nam, vận chuyển hàng hóa, hàng siêu trường siêu trọng, xe tải chở hàng, container, chuyển nhà và kho xưởng trọn gói tại Đà Nẵng & toàn quốc. Hotline: 0935.112.900." />

  <!-- Open Graph / Social Share Thumbnail sử dụng chính ảnh Logo trang web -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="CÔNG TY TNHH RUBY TRANSPORT" />
  <meta property="og:title" content="CÔNG TY TNHH RUBY TRANSPORT | Vận Tải Bắc Nam & Logistics Đà Nẵng" />
  <meta property="og:description" content="Dịch vụ vận tải Bắc Nam, xe tải chở hàng, container, siêu trường siêu trọng, chuyển nhà & kho xưởng trọn gói. Địa chỉ: 626/8 đường 2 tháng 9, Phường Hòa Cường, TP Đà Nẵng. Hotline: 0935.112.900." />
  <meta property="og:url" content="https://rubytransport.com" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk" />
  <meta property="og:image:alt" content="Logo Công Ty TNHH Ruby Transport" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH RUBY TRANSPORT | rubytransport.com" />
  <meta name="twitter:description" content="Vận tải Bắc Nam, xe tải, container, chuyển nhà & kho xưởng trọn gói tại Đà Nẵng. Hotline: 0935.112.900." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome cho các icon gọn đẹp -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            ruby: {
              50: '#FEF2F2',
              100: '#FEE2E2',
              200: '#FECACA',
              500: '#DC2626',
              600: '#B91C1C',
              700: '#991B1B',
              800: '#7F1D1D',
              900: '#5C1115',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ============================================================
       CẤU HÌNH CHỐNG TRÀN VIỀN & KHUNG 98% CHIỀU NGANG MÁY TÍNH
       ============================================================ */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #1e293b;
      background-color: #ffffff;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung chứa chuẩn Flatsome: 98% chiều ngang màn hình trên máy tính, 100% gọn gàng trên điện thoại */
    .rt-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .rt-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* ============================================================
       BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY - CHUẨN KÍCH THƯỚC PC & MOBILE
       - Mobile: 300 × 250 px
       - Desktop: tỉ lệ chuẩn 1920 × 1000 px (vừa khít khung 98%)
       ============================================================ */
    .rt-banner-shell {
      position: relative;
      overflow: hidden;
      margin-left: auto;
      margin-right: auto;
      background-color: #1a0b0e;
      /* Điện thoại: 300 x 250 px */
      width: 300px;
      max-width: calc(100% - 16px);
      height: 250px;
      border-radius: 12px;
    }

    @media (min-width: 640px) and (max-width: 1023px) {
      .rt-banner-shell {
        width: 100%;
        max-width: 100%;
        height: auto;
        aspect-ratio: 16 / 9;
        border-radius: 12px;
      }
    }

    @media (min-width: 1024px) {
      .rt-banner-shell {
        width: 100%;
        max-width: 1920px;
        height: auto;
        aspect-ratio: 1920 / 1000;
        max-height: 1000px;
        border-radius: 14px;
      }
    }

    /* Hiệu ứng trượt sang phải mượt mà cho từng slide */
    .rt-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      transition: transform 0.75s cubic-bezier(0.25, 0.8, 0.25, 1), opacity 0.4s ease;
      will-change: transform;
    }

    /* Menu Dropdown chuẩn Flatsome trên máy tính */
    .desktop-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    .desktop-dropdown:hover .desktop-dropdown-menu,
    .desktop-dropdown.is-open .desktop-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Đường kẻ tiêu đề section chuẩn UX Builder Flatsome */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
    }

    .flatsome-section-title::before,
    .flatsome-section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background-color: #e2e8f0;
    }

    /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi */
    @keyframes softPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.45); }
      50% { box-shadow: 0 0 0 9px rgba(185, 28, 28, 0); }
    }

    .pulse-hotline {
      animation: softPulse 2.2s infinite;
    }

    /* Ẩn thanh cuộn ngang phụ trên thanh lọc nếu có */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-slate-800 antialiased">
  <!-- Bọc toàn bộ nội dung đảm bảo tuyệt đối không tràn viền / không lệch phải -->
  <div id="page-wrapper" class="w-full max-w-full overflow-x-hidden">

    <!-- ============================================================
         HEADER FLATSOME 2 HÀNG:
         - Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm (KHÔNG nút gọi ngay)
         - Hàng dưới: Danh mục 1 hàng gọn đẹp + Dropdown cho cả PC & Mobile
         ============================================================ -->
    <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
      <!-- HÀNG TRÊN: Logo (trái) + Thanh tìm kiếm (phải) + Nút mở danh mục trên điện thoại -->
      <div class="rt-container py-2 sm:py-2.5">
        <div class="flex items-center justify-between gap-2.5 sm:gap-5">
          <!-- Logo Công ty TNHH Ruby Transport (chỉnh gọn nhỏ tinh tế) -->
          <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group focus:outline-none" aria-label="Trang chủ Ruby Transport">
            <img
              src="https://lh3.googleusercontent.com/d/1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk"
              alt="Logo Công Ty TNHH Ruby Transport"
              class="h-9 sm:h-11 w-auto max-w-[125px] sm:max-w-[165px] object-contain rounded"
              onerror="handleDriveImgError(this, '1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk', 'RUBY TRANSPORT')"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs md:text-sm font-extrabold text-ruby-700 tracking-tight whitespace-nowrap">RUBY TRANSPORT</span>
              <span class="text-[10.5px] font-medium text-slate-500 whitespace-nowrap">rubytransport.com</span>
            </div>
          </a>

          <!-- Thanh tìm kiếm đặt gọn ở hàng trên -->
          <form id="headerSearchForm" class="flex-1 max-w-md ml-auto flex items-center" role="search">
            <div class="relative w-full flex items-center">
              <input
                id="headerSearchInput"
                type="text"
                placeholder="Tìm dịch vụ vận tải..."
                aria-label="Tìm kiếm dịch vụ vận tải"
                class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm text-slate-700 bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-ruby-600 focus:ring-1 focus:ring-ruby-600 transition"
              />
              <button
                type="submit"
                aria-label="Tìm kiếm"
                class="absolute right-0 top-0 h-9 sm:h-10 w-9 sm:w-10 flex items-center justify-center bg-ruby-700 hover:bg-ruby-800 text-white rounded-r-lg transition"
              >
                <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
              </button>
            </div>
          </form>

          <!-- Nút mở menu gọn trên điện thoại -->
          <button
            id="mobileMenuToggle"
            type="button"
            aria-label="Mở danh mục trang web"
            aria-expanded="false"
            class="lg:hidden shrink-0 h-9 px-2.5 flex items-center gap-1.5 rounded-lg border border-ruby-700 text-ruby-700 hover:bg-ruby-50 text-xs font-semibold transition"
          >
            <i id="mobileMenuIcon" class="fa-solid fa-bars text-sm"></i>
            <span class="whitespace-nowrap">Danh mục</span>
          </button>
        </div>
      </div>

      <!-- HÀNG DƯỚI (MÁY TÍNH): Thanh danh mục 1 hàng chữ nhỏ gọn, viết liền không xuống dòng tên danh mục -->
      <nav class="hidden lg:block bg-ruby-700 text-white border-t border-ruby-800" aria-label="Danh mục chính máy tính">
        <div class="rt-container">
          <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0 m-0 list-none">
            <li class="shrink-0">
              <a href="#trang-chu" class="inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-ruby-800 rounded transition">
                TRANG CHỦ
              </a>
            </li>
            <li class="shrink-0">
              <a href="#gioi-thieu" class="inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-ruby-800 rounded transition">
                GIỚI THIỆU
              </a>
            </li>

            <!-- Mục DỊCH VỤ có nút Dropdown trên máy tính -->
            <li class="relative shrink-0 desktop-dropdown" id="desktopServiceDropdown">
              <div class="inline-flex items-center">
                <a href="#dich-vu" class="inline-flex items-center pl-3 pr-1.5 py-2.5 text-[12.5px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-ruby-800 rounded-l transition">
                  DỊCH VỤ
                </a>
                <button
                  type="button"
                  id="desktopServiceBtn"
                  aria-label="Mở danh sách dịch vụ"
                  aria-expanded="false"
                  class="inline-flex items-center justify-center pr-2.5 pl-1 py-2.5 text-[11px] hover:bg-ruby-800 rounded-r transition"
                >
                  <i class="fa-solid fa-chevron-down"></i>
                </button>
              </div>
              <!-- Menu con thả xuống -->
              <ul class="desktop-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-1.5 z-50 list-none">
                <li>
                  <a href="#dich-vu" onclick="selectServiceFilter('bac-nam')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-ruby-50 hover:text-ruby-700 transition">
                    Dịch vụ Vận tải Bắc Nam
                  </a>
                </li>
                <li>
                  <a href="#dich-vu" onclick="selectServiceFilter('hang-hoa')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-ruby-50 hover:text-ruby-700 transition">
                    Dịch vụ vận chuyển hàng hoá
                  </a>
                </li>
                <li>
                  <a href="#dich-vu" onclick="selectServiceFilter('sieu-truong')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-ruby-50 hover:text-ruby-700 transition">
                    Dịch vụ Vận chuyển hàng siêu trường, siêu trọng
                  </a>
                </li>
                <li>
                  <a href="#dich-vu" onclick="selectServiceFilter('xe-tai')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-ruby-50 hover:text-ruby-700 transition">
                    Dịch vụ xe tải chở hàng
                  </a>
                </li>
                <li>
                  <a href="#dich-vu" onclick="selectServiceFilter('container')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-ruby-50 hover:text-ruby-700 transition">
                    Vận chuyển container
                  </a>
                </li>
                <li>
                  <a href="#dich-vu" onclick="selectServiceFilter('chuyen-nha')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-ruby-50 hover:text-ruby-700 transition">
                    Dịch vụ chuyển nhà trọn gói
                  </a>
                </li>
                <li>
                  <a href="#dich-vu" onclick="selectServiceFilter('kho-xuong')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-ruby-50 hover:text-ruby-700 transition">
                    Dịch vụ chuyển kho xưởng trọn gói
                  </a>
                </li>
              </ul>
            </li>

            <li class="shrink-0">
              <a href="#bang-gia" class="inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-ruby-800 rounded transition">
                BẢNG GIÁ
              </a>
            </li>
            <li class="shrink-0">
              <a href="#tin-tuc" class="inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-ruby-800 rounded transition">
                TIN TỨC
              </a>
            </li>
            <li class="shrink-0">
              <a href="#lien-he" class="inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-ruby-800 rounded transition">
                LIÊN HỆ
              </a>
            </li>
          </ul>
        </div>
      </nav>

      <!-- HÀNG DƯỚI (ĐIỆN THOẠI): Thanh danh mục gọn có dropdown thả xuống đẹp mắt -->
      <div class="lg:hidden bg-ruby-700 text-white border-t border-ruby-800">
        <div class="rt-container py-1.5 flex items-center justify-between gap-2">
          <div class="flex items-center gap-1 overflow-x-auto no-scrollbar">
            <a href="#trang-chu" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-ruby-800">Trang chủ</a>
            <a href="#dich-vu" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-ruby-800">Dịch vụ</a>
            <a href="#bang-gia" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-ruby-800">Bảng giá</a>
            <a href="#tin-tuc" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-ruby-800">Tin tức</a>
            <a href="#lien-he" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-ruby-800">Liên hệ</a>
          </div>
          <button
            type="button"
            id="mobileBarDropdownBtn"
            aria-label="Mở rộng danh mục"
            class="shrink-0 px-2 py-1 bg-ruby-800 hover:bg-ruby-900 rounded text-[11px] font-semibold flex items-center gap-1 whitespace-nowrap"
          >
            <span>Menu</span>
            <i class="fa-solid fa-chevron-down text-[10px]"></i>
          </button>
        </div>

        <!-- Menu Dropdown thả xuống cho điện thoại -->
        <div id="mobileDrawerMenu" class="hidden bg-white text-slate-800 border-t border-slate-200 shadow-lg">
          <ul class="divide-y divide-slate-100 list-none m-0 p-0">
            <li>
              <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-xs font-semibold uppercase text-slate-800 hover:bg-ruby-50 hover:text-ruby-700">TRANG CHỦ</a>
            </li>
            <li>
              <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-xs font-semibold uppercase text-slate-800 hover:bg-ruby-50 hover:text-ruby-700">GIỚI THIỆU</a>
            </li>
            <li>
              <div class="flex items-center justify-between">
                <a href="#dich-vu" onclick="closeMobileMenu()" class="flex-1 px-4 py-2.5 text-xs font-semibold uppercase text-slate-800 hover:bg-ruby-50 hover:text-ruby-700">DỊCH VỤ</a>
                <button
                  type="button"
                  id="mobileSubServiceBtn"
                  aria-label="Mở danh mục dịch vụ con"
                  class="px-4 py-2.5 text-ruby-700 hover:bg-ruby-50 border-l border-slate-100"
                >
                  <i id="mobileSubServiceIcon" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
              </div>
              <!-- 7 Dịch vụ con trên điện thoại -->
              <ul id="mobileSubServiceList" class="hidden bg-slate-50 border-t border-slate-100 divide-y divide-slate-100 list-none m-0 p-0">
                <li><a href="#dich-vu" onclick="selectServiceFilter('bac-nam'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-xs text-slate-700 hover:text-ruby-700">Dịch vụ Vận tải Bắc Nam</a></li>
                <li><a href="#dich-vu" onclick="selectServiceFilter('hang-hoa'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-xs text-slate-700 hover:text-ruby-700">Dịch vụ vận chuyển hàng hoá</a></li>
                <li><a href="#dich-vu" onclick="selectServiceFilter('sieu-truong'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-xs text-slate-700 hover:text-ruby-700">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
                <li><a href="#dich-vu" onclick="selectServiceFilter('xe-tai'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-xs text-slate-700 hover:text-ruby-700">Dịch vụ xe tải chở hàng</a></li>
                <li><a href="#dich-vu" onclick="selectServiceFilter('container'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-xs text-slate-700 hover:text-ruby-700">Vận chuyển container</a></li>
                <li><a href="#dich-vu" onclick="selectServiceFilter('chuyen-nha'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-xs text-slate-700 hover:text-ruby-700">Dịch vụ chuyển nhà trọn gói</a></li>
                <li><a href="#dich-vu" onclick="selectServiceFilter('kho-xuong'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-xs text-slate-700 hover:text-ruby-700">Dịch vụ chuyển kho xưởng trọn gói</a></li>
              </ul>
            </li>
            <li>
              <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-xs font-semibold uppercase text-slate-800 hover:bg-ruby-50 hover:text-ruby-700">BẢNG GIÁ</a>
            </li>
            <li>
              <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-xs font-semibold uppercase text-slate-800 hover:bg-ruby-50 hover:text-ruby-700">TIN TỨC</a>
            </li>
            <li>
              <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-xs font-semibold uppercase text-slate-800 hover:bg-ruby-50 hover:text-ruby-700">LIÊN HỆ</a>
            </li>
          </ul>
        </div>
      </div>
    </header>

    <!-- ============================================================
         SECTION 1: BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY (2 SLIDE BẰNG NHAU)
         - Máy tính: tỉ lệ 1920 × 1000 px
         - Điện thoại: 300 × 250 px
         - Nền đậm đọc rõ chữ, chữ & hình nằm trọn bên trong, cách xa viền
         ============================================================ -->
    <section id="trang-chu" class="py-3 sm:py-4 bg-slate-50">
      <div class="rt-container">
        <div
          id="heroBanner"
          class="rt-banner-shell shadow-lg border border-slate-200 select-none"
          aria-roledescription="carousel"
          aria-label="Banner Ruby Transport"
        >
          <!-- SLIDE 1 -->
          <div class="rt-slide" data-slide-index="0">
            <img
              src="https://lh3.googleusercontent.com/d/152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
              alt="Dịch vụ Vận tải Bắc Nam Ruby Transport"
              class="absolute inset-0 w-full h-full object-cover object-center"
              onerror="handleDriveImgError(this, '152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj', 'VAN TAI BAC NAM')"
            />
            <!-- Lớp phủ nền đậm giúp chữ nổi bật và dễ đọc tuyệt đối -->
            <div class="absolute inset-0" style="background: linear-gradient(125deg, rgba(15, 23, 42, 0.88) 0%, rgba(127, 29, 29, 0.80) 58%, rgba(15, 23, 42, 0.84) 100%);"></div>

            <!-- Vùng chữ cách xa viền an toàn cho cả 300x250 lẫn 1920x1000 -->
            <div class="relative z-10 w-full h-full flex flex-col justify-center items-center text-center px-7 py-6 sm:px-14 sm:py-10 lg:px-28 lg:py-16">
              <p class="text-[10px] sm:text-sm lg:text-lg font-bold uppercase tracking-widest text-amber-300 mb-1.5 sm:mb-3">
                CÔNG TY TNHH RUBY TRANSPORT
              </p>
              <h1 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl xl:text-6xl font-extrabold text-white tracking-tight max-w-4xl drop-shadow">
                VẬN TẢI BẮC NAM &amp; HÀNG HÓA CHUYÊN NGHIỆP
              </h1>
              <p class="mt-2 sm:mt-4 text-[11px] leading-relaxed sm:text-sm lg:text-xl text-slate-100 max-w-2xl">
                Lịch xe chạy mỗi ngày tại Đà Nẵng và toàn quốc — An toàn tuyệt đối, đúng tiến độ, cước phí tối ưu.
              </p>
              <div class="mt-3 sm:mt-6 lg:mt-8 flex items-center justify-center gap-2 sm:gap-4">
                <a href="#bao-gia-form" class="px-3.5 py-1.5 sm:px-6 sm:py-2.5 lg:px-8 lg:py-3.5 bg-ruby-600 hover:bg-ruby-500 text-white text-[11px] sm:text-sm lg:text-base font-bold rounded-lg shadow-md transition whitespace-nowrap">
                  Nhận Báo Giá Ngay
                </a>
                <a href="#dich-vu" class="hidden sm:inline-flex px-5 py-2.5 lg:px-7 lg:py-3.5 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-sm lg:text-base font-semibold rounded-lg transition whitespace-nowrap">
                  Xem Dịch Vụ
                </a>
              </div>
            </div>
          </div>

          <!-- SLIDE 2 -->
          <div class="rt-slide" data-slide-index="1">
            <img
              src="https://lh3.googleusercontent.com/d/1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp"
              alt="Vận chuyển Container và Hàng Siêu Trường Siêu Trọng"
              class="absolute inset-0 w-full h-full object-cover object-center"
              onerror="handleDriveImgError(this, '1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp', 'CONTAINER & SIÊU TRỌNG')"
            />
            <!-- Lớp phủ nền đậm đồng bộ màu Ruby & Slate -->
            <div class="absolute inset-0" style="background: linear-gradient(125deg, rgba(15, 23, 42, 0.90) 0%, rgba(136, 19, 23, 0.80) 55%, rgba(15, 23, 42, 0.85) 100%);"></div>

            <!-- Vùng chữ cách xa viền an toàn cho cả 300x250 lẫn 1920x1000 -->
            <div class="relative z-10 w-full h-full flex flex-col justify-center items-center text-center px-7 py-6 sm:px-14 sm:py-10 lg:px-28 lg:py-16">
              <p class="text-[10px] sm:text-sm lg:text-lg font-bold uppercase tracking-widest text-amber-300 mb-1.5 sm:mb-3">
                GIẢI PHÁP LOGISTICS TOÀN DIỆN
              </p>
              <h2 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl xl:text-6xl font-extrabold text-white tracking-tight max-w-4xl drop-shadow">
                CONTAINER, SIÊU TRƯỜNG SIÊU TRỌNG &amp; KHO XƯỞNG
              </h2>
              <p class="mt-2 sm:mt-4 text-[11px] leading-relaxed sm:text-sm lg:text-xl text-slate-100 max-w-2xl">
                Đội xe tải đa trọng tải, chuyển nhà &amp; chuyển kho xưởng trọn gói nhanh gọn, bảo hiểm hàng hóa 100%.
              </p>
              <div class="mt-3 sm:mt-6 lg:mt-8 flex items-center justify-center gap-2 sm:gap-4">
                <a href="#dich-vu" class="px-3.5 py-1.5 sm:px-6 sm:py-2.5 lg:px-8 lg:py-3.5 bg-ruby-600 hover:bg-ruby-500 text-white text-[11px] sm:text-sm lg:text-base font-bold rounded-lg shadow-md transition whitespace-nowrap">
                  Khám Phá Dịch Vụ
                </a>
                <a href="#bang-gia" class="hidden sm:inline-flex px-5 py-2.5 lg:px-7 lg:py-3.5 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-sm lg:text-base font-semibold rounded-lg transition whitespace-nowrap">
                  Xem Bảng Giá
                </a>
              </div>
            </div>
          </div>

          <!-- Nút chuyển slide trái/phải gọn gàng -->
          <button
            type="button"
            id="bannerPrevBtn"
            aria-label="Slide trước"
            class="absolute left-1.5 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-ruby-700 text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-left text-[10px] sm:text-sm"></i>
          </button>
          <button
            type="button"
            id="bannerNextBtn"
            aria-label="Slide tiếp theo"
            class="absolute right-1.5 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-ruby-700 text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-right text-[10px] sm:text-sm"></i>
          </button>

          <!-- Chấm chỉ báo slide đặt gọn ở đáy -->
          <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" class="banner-dot w-2.5 h-2.5 rounded-full bg-white transition" data-dot="0" aria-label="Banner 1"></button>
            <button type="button" class="banner-dot w-2.5 h-2.5 rounded-full bg-white/45 transition" data-dot="1" aria-label="Banner 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================
         SECTION 2: DỊCH VỤ VẬN TẢI (CHUẨN FLATSOME PRODUCT GRID)
         - Điện thoại: chia 2 cột rõ ràng, tên dịch vụ nhỏ chuẩn Flatsome
           hiển thị đầy đủ không tràn viền / không thiếu chữ
         - Không gắn nhãn dán thừa trên sản phẩm
         ============================================================ -->
    <section id="dich-vu" class="py-8 sm:py-12 bg-white">
      <div class="rt-container">
        <!-- Tiêu đề Flatsome -->
        <div class="flatsome-section-title mb-3 sm:mb-4">
          <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold uppercase text-ruby-700 tracking-wide text-center px-2">
            DỊCH VỤ VẬN TẢI RUBY TRANSPORT
          </h2>
        </div>

        <!-- Thanh lọc danh mục dịch vụ chữ nhỏ gọn, viết liền không xuống dòng tên danh mục -->
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-5 sm:mb-7" id="serviceFilterBar">
          <button type="button" data-filter="all" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold whitespace-nowrap bg-ruby-700 text-white transition">
            Tất cả dịch vụ
          </button>
          <button type="button" data-filter="bac-nam" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Vận tải Bắc Nam
          </button>
          <button type="button" data-filter="hang-hoa" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Vận chuyển hàng hoá
          </button>
          <button type="button" data-filter="sieu-truong" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Hàng siêu trường, siêu trọng
          </button>
          <button type="button" data-filter="xe-tai" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Xe tải chở hàng
          </button>
          <button type="button" data-filter="container" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Vận chuyển container
          </button>
          <button type="button" data-filter="chuyen-nha" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Chuyển nhà trọn gói
          </button>
          <button type="button" data-filter="kho-xuong" class="service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Chuyển kho xưởng trọn gói
          </button>
        </div>

        <!-- Thông báo kết quả tìm kiếm (chỉ hiện khi người dùng tìm kiếm) -->
        <div id="searchStatusBanner" class="hidden mb-4 px-4 py-2.5 bg-ruby-50 border border-ruby-200 rounded-lg flex items-center justify-between gap-2 text-xs sm:text-sm text-ruby-800">
          <span id="searchStatusText"></span>
          <button type="button" onclick="resetSearch()" class="font-semibold underline hover:text-ruby-600 whitespace-nowrap">Xem tất cả</button>
        </div>

        <!-- Lưới sản phẩm/dịch vụ chuẩn Flatsome: 2 cột trên điện thoại, 3 cột tablet, 4 cột PC -->
        <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
          <!-- Render tự động bằng JavaScript từ dữ liệu thực tế -->
        </div>
      </div>
    </section>

    <!-- ============================================================
         SECTION 3: GIỚI THIỆU CÔNG TY TNHH RUBY TRANSPORT
         ============================================================ -->
    <section id="gioi-thieu" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-200">
      <div class="rt-container">
        <div class="flatsome-section-title mb-6 sm:mb-8">
          <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold uppercase text-ruby-700 tracking-wide text-center px-2">
            GIỚI THIỆU CÔNG TY TNHH RUBY TRANSPORT
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden shadow-md border border-slate-200 bg-white">
              <img
                src="https://lh3.googleusercontent.com/d/1kefuO2zkgpTuD0GblMeMJygZB127IMA9"
                alt="Đội xe Công ty TNHH Ruby Transport Đà Nẵng"
                class="w-full aspect-[16/10] object-cover"
                onerror="handleDriveImgError(this, '1kefuO2zkgpTuD0GblMeMJygZB127IMA9', 'RUBY TRANSPORT DA NANG')"
              />
            </div>
          </div>

          <div class="lg:col-span-7 space-y-3.5 text-slate-700 text-xs sm:text-sm lg:text-[15px] leading-relaxed">
            <p>
              <strong class="text-ruby-700">CÔNG TY TNHH RUBY TRANSPORT</strong> (MST: <strong>0402196169</strong>) là đơn vị vận tải và logistics uy tín có trụ sở tại <strong>626/8 đường 2 tháng 9, Phường Hòa Cường, TP Đà Nẵng</strong>. Chúng tôi chuyên cung cấp giải pháp vận chuyển hàng hóa đường bộ tuyến Bắc – Trung – Nam, cho thuê xe tải chở hàng, vận chuyển container, hàng siêu trường siêu trọng và dịch vụ chuyển nhà, chuyển kho xưởng trọn gói.
            </p>
            <p>
              Với đội xe đa dạng trọng tải từ 500kg đến 30 tấn, đầu kéo container và moóc lùn chuyên dụng cùng đội ngũ tài xế giàu kinh nghiệm, Ruby Transport cam kết tiến độ chuẩn xác, an toàn hàng hóa và tối ưu chi phí vận hành cho mọi doanh nghiệp, khách hàng cá nhân.
            </p>

            <!-- 4 điểm mạnh dạng lưới đơn giản dễ làm lại trên UX Builder Flatsome -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 sm:gap-3 pt-2">
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <i class="fa-solid fa-truck-fast text-ruby-700 text-lg mb-1.5"></i>
                <p class="text-xs font-bold text-slate-800">Xe chạy mỗi ngày</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Tuyến Bắc - Trung - Nam</p>
              </div>
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <i class="fa-solid fa-shield-halved text-ruby-700 text-lg mb-1.5"></i>
                <p class="text-xs font-bold text-slate-800">An toàn 100%</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Hợp đồng &amp; bảo hiểm rõ ràng</p>
              </div>
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <i class="fa-solid fa-hand-holding-dollar text-ruby-700 text-lg mb-1.5"></i>
                <p class="text-xs font-bold text-slate-800">Giá cước tối ưu</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Không phát sinh phụ phí</p>
              </div>
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <i class="fa-solid fa-headset text-ruby-700 text-lg mb-1.5"></i>
                <p class="text-xs font-bold text-slate-800">Hỗ trợ 24/7</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Theo dõi hành trình GPS</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================
         SECTION 4: BẢNG GIÁ THAM KHẢO DỊCH VỤ VẬN TẢI
         ============================================================ -->
    <section id="bang-gia" class="py-8 sm:py-12 bg-white">
      <div class="rt-container">
        <div class="flatsome-section-title mb-5 sm:mb-7">
          <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold uppercase text-ruby-700 tracking-wide text-center px-2">
            BẢNG GIÁ VẬN CHUYỂN THAM KHẢO
          </h2>
        </div>

        <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
          <table class="w-full text-left border-collapse min-w-[520px]">
            <thead>
              <tr class="bg-ruby-700 text-white text-xs sm:text-sm">
                <th class="py-3 px-3.5 font-semibold">Loại hình dịch vụ</th>
                <th class="py-3 px-3.5 font-semibold">Tuyến / Quy cách</th>
                <th class="py-3 px-3.5 font-semibold">Đơn giá tham khảo</th>
                <th class="py-3 px-3.5 font-semibold text-center">Đăng ký</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
              <tr class="hover:bg-ruby-50/40 transition">
                <td class="py-3 px-3.5 font-semibold text-slate-900">Vận tải Bắc Nam (Hàng ghép)</td>
                <td class="py-3 px-3.5">Đà Nẵng ↔ Hà Nội / TP.HCM</td>
                <td class="py-3 px-3.5 font-bold text-ruby-700">Từ 1.200đ / kg — 380.000đ / khối</td>
                <td class="py-3 px-3.5 text-center">
                  <button type="button" onclick="prefillQuote('Dịch vụ Vận tải Bắc Nam')" class="px-3 py-1.5 bg-ruby-700 hover:bg-ruby-800 text-white text-xs font-semibold rounded-lg transition whitespace-nowrap">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-ruby-50/40 transition bg-slate-50/60">
                <td class="py-3 px-3.5 font-semibold text-slate-900">Xe tải chở hàng nguyên chuyến</td>
                <td class="py-3 px-3.5">Xe 1.5T – 3.5T – 5T – 8T – 15T</td>
                <td class="py-3 px-3.5 font-bold text-ruby-700">Từ 450.000đ / chuyến nội thành</td>
                <td class="py-3 px-3.5 text-center">
                  <button type="button" onclick="prefillQuote('Dịch vụ xe tải chở hàng')" class="px-3 py-1.5 bg-ruby-700 hover:bg-ruby-800 text-white text-xs font-semibold rounded-lg transition whitespace-nowrap">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-ruby-50/40 transition">
                <td class="py-3 px-3.5 font-semibold text-slate-900">Vận chuyển Container 20ft / 40ft</td>
                <td class="py-3 px-3.5">Cảng Tiên Sa – KCN – Liên tỉnh</td>
                <td class="py-3 px-3.5 font-bold text-ruby-700">Báo giá theo tuyến &amp; trọng tải</td>
                <td class="py-3 px-3.5 text-center">
                  <button type="button" onclick="prefillQuote('Vận chuyển container')" class="px-3 py-1.5 bg-ruby-700 hover:bg-ruby-800 text-white text-xs font-semibold rounded-lg transition whitespace-nowrap">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-ruby-50/40 transition bg-slate-50/60">
                <td class="py-3 px-3.5 font-semibold text-slate-900">Hàng siêu trường, siêu trọng</td>
                <td class="py-3 px-3.5">Moóc lùn, xe cẩu, máy công trình</td>
                <td class="py-3 px-3.5 font-bold text-ruby-700">Khảo sát miễn phí &amp; báo giá nhanh</td>
                <td class="py-3 px-3.5 text-center">
                  <button type="button" onclick="prefillQuote('Dịch vụ Vận chuyển hàng siêu trường, siêu trọng')" class="px-3 py-1.5 bg-ruby-700 hover:bg-ruby-800 text-white text-xs font-semibold rounded-lg transition whitespace-nowrap">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-ruby-50/40 transition">
                <td class="py-3 px-3.5 font-semibold text-slate-900">Chuyển nhà &amp; Kho xưởng trọn gói</td>
                <td class="py-3 px-3.5">Tháo lắp, đóng gói, bốc xếp A–Z</td>
                <td class="py-3 px-3.5 font-bold text-ruby-700">Từ 800.000đ / gói trọn bộ</td>
                <td class="py-3 px-3.5 text-center">
                  <button type="button" onclick="prefillQuote('Dịch vụ chuyển nhà trọn gói')" class="px-3 py-1.5 bg-ruby-700 hover:bg-ruby-800 text-white text-xs font-semibold rounded-lg transition whitespace-nowrap">Báo giá</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-[11.5px] sm:text-xs text-slate-500 mt-2.5 text-center">
          * Lưu ý: Giá cước thực tế phụ thuộc vào loại hàng hóa, khối lượng và quãng đường. Liên hệ Hotline <strong class="text-ruby-700">0935.112.900</strong> để nhận ưu đãi chiết khấu cho doanh nghiệp.
        </p>
      </div>
    </section>

    <!-- ============================================================
         SECTION 5: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
         ============================================================ -->
    <section id="bao-gia-form" class="py-8 sm:py-12 bg-slate-900 text-white">
      <div class="rt-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
          <!-- Thông tin tư vấn nhanh bên trái -->
          <div class="lg:col-span-5 space-y-3.5">
            <h2 class="text-lg sm:text-2xl lg:text-3xl font-extrabold uppercase text-white leading-tight">
              ĐĂNG KÝ YÊU CẦU &amp; NHẬN BÁO GIÁ NHANH
            </h2>
            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
              Quý khách vui lòng điền thông tin tuyến đường và loại hàng hóa cần vận chuyển. Đội ngũ điều vận của <strong>CÔNG TY TNHH RUBY TRANSPORT</strong> sẽ phản hồi phương án xe và báo giá chi tiết trong vòng 10 phút.
            </p>
            <div class="space-y-2.5 pt-2 text-xs sm:text-sm text-slate-200">
              <div class="flex items-start gap-2.5">
                <i class="fa-solid fa-location-dot text-ruby-500 mt-1 shrink-0"></i>
                <span>626/8 đường 2 tháng 9, Phường Hòa Cường, TP Đà Nẵng</span>
              </div>
              <div class="flex items-center gap-2.5">
                <i class="fa-solid fa-phone text-ruby-500 shrink-0"></i>
                <span>Hotline / Zalo: <a href="tel:0935112900" class="font-bold text-amber-300 hover:underline">0935.112.900</a></span>
              </div>
              <div class="flex items-center gap-2.5">
                <i class="fa-solid fa-globe text-ruby-500 shrink-0"></i>
                <span>Website: <strong class="text-white">rubytransport.com</strong></span>
              </div>
            </div>
          </div>

          <!-- Form báo giá chuẩn UX Builder -->
          <div class="lg:col-span-7">
            <form id="quoteRequestForm" class="bg-white text-slate-800 rounded-xl p-4 sm:p-6 shadow-xl border border-slate-200 space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="quoteName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên / Tên công ty *</label>
                  <input id="quoteName" type="text" required placeholder="Nhập họ và tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-ruby-600 focus:ring-1 focus:ring-ruby-600" />
                </div>
                <div>
                  <label for="quotePhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="quotePhone" type="tel" required placeholder="Ví dụ: 0935.112.900" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-ruby-600 focus:ring-1 focus:ring-ruby-600" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="quoteService" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                  <select id="quoteService" required class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-ruby-600 focus:ring-1 focus:ring-ruby-600">
                    <option value="Dịch vụ Vận tải Bắc Nam">Dịch vụ Vận tải Bắc Nam</option>
                    <option value="Dịch vụ vận chuyển hàng hoá">Dịch vụ vận chuyển hàng hoá</option>
                    <option value="Dịch vụ Vận chuyển hàng siêu trường, siêu trọng">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</option>
                    <option value="Dịch vụ xe tải chở hàng">Dịch vụ xe tải chở hàng</option>
                    <option value="Vận chuyển container">Vận chuyển container</option>
                    <option value="Dịch vụ chuyển nhà trọn gói">Dịch vụ chuyển nhà trọn gói</option>
                    <option value="Dịch vụ chuyển kho xưởng trọn gói">Dịch vụ chuyển kho xưởng trọn gói</option>
                  </select>
                </div>
                <div>
                  <label for="quoteRoute" class="block text-xs font-semibold text-slate-700 mb-1">Tuyến đường (Điểm đi – Điểm đến)</label>
                  <input id="quoteRoute" type="text" placeholder="Ví dụ: Đà Nẵng đi TP.HCM / Hà Nội" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-ruby-600 focus:ring-1 focus:ring-ruby-600" />
                </div>
              </div>

              <div>
                <label for="quoteNote" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả hàng hóa / Trọng lượng / Thời gian dự kiến</label>
                <textarea id="quoteNote" rows="3" placeholder="Nhập loại hàng, số tấn/số khối, yêu cầu xe cẩu hoặc bốc xếp..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-ruby-600 focus:ring-1 focus:ring-ruby-600"></textarea>
              </div>

              <!-- Hộp thông báo trạng thái gửi form (thay thế alert) -->
              <div id="quoteFeedback" class="hidden rounded-lg p-3 text-xs sm:text-sm font-medium"></div>

              <button type="submit" class="w-full py-2.5 sm:py-3 bg-ruby-700 hover:bg-ruby-800 text-white text-xs sm:text-sm font-bold uppercase tracking-wide rounded-lg shadow transition flex items-center justify-center gap-2">
                <i class="fa-solid fa-paper-plane"></i>
                <span>Gửi Yêu Cầu Báo Giá Ngay</span>
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================
         SECTION 6: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ
         - Sử dụng đủ 4 hình ảnh Tin tức thực tế từ Google Drive
         - Chia 2 cột trên điện thoại, 4 cột trên máy tính
         ============================================================ -->
    <section id="tin-tuc" class="py-8 sm:py-12 bg-white">
      <div class="rt-container">
        <div class="flatsome-section-title mb-3 sm:mb-4">
          <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold uppercase text-ruby-700 tracking-wide text-center px-2">
            TIN TỨC &amp; DANH MỤC BÀI VIẾT
          </h2>
        </div>

        <!-- Danh mục bài viết chữ nhỏ gọn trên trang chủ -->
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-5 sm:mb-7" id="newsCategoryBar">
          <button type="button" data-news-cat="all" class="news-cat-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold whitespace-nowrap bg-ruby-700 text-white transition">
            Tất cả bài viết
          </button>
          <button type="button" data-news-cat="kinh-nghiem" class="news-cat-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Kinh nghiệm vận tải
          </button>
          <button type="button" data-news-cat="giai-phap" class="news-cat-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Giải pháp kho xưởng
          </button>
          <button type="button" data-news-cat="tin-tuyen" class="news-cat-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition">
            Lịch trình &amp; Cước phí
          </button>
        </div>

        <!-- Lưới bài viết: 2 cột điện thoại, 4 cột máy tính -->
        <div id="newsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
          <!-- Render bằng JavaScript -->
        </div>
      </div>
    </section>

    <!-- ============================================================
         SECTION 7: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
         ============================================================ -->
    <section id="lien-he" class="py-8 sm:py-12 bg-slate-50 border-t border-slate-200">
      <div class="rt-container">
        <div class="flatsome-section-title mb-6 sm:mb-8">
          <h2 class="text-base sm:text-xl lg:text-2xl font-extrabold uppercase text-ruby-700 tracking-wide text-center px-2">
            BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE RUBY TRANSPORT
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">
          <!-- BẢN ĐỒ GOOGLE MAP ĐƯA RA NGOÀI TRANG CHỦ (7 cột PC) -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2 bg-white">
              <div class="flex items-center gap-2">
                <i class="fa-solid fa-map-location-dot text-ruby-700 text-base"></i>
                <h3 class="text-xs sm:text-sm font-bold text-slate-800 uppercase">Bản Đồ Google Map — Trụ Sở Đà Nẵng</h3>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=626/8+đường+2+tháng+9,+Phường+Hòa+Cường,+TP+Đà+Nẵng"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-ruby-700 hover:underline whitespace-nowrap"
              >
                Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>
            <div class="w-full flex-1 min-h-[270px] sm:min-h-[340px]">
              <iframe
                title="Bản đồ Công ty TNHH Ruby Transport - 626/8 đường 2 tháng 9, Phường Hòa Cường, TP Đà Nẵng"
                src="https://maps.google.com/maps?q=626%2F8%20%C4%91%C6%B0%E1%BB%9Dng%202%20th%C3%A1ng%209%2C%20Ph%C6%B0%E1%BB%9Dng%20H%C3%B2a%20C%C6%B0%E1%BB%9Dng%2C%20TP%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full min-h-[270px] sm:min-h-[340px] border-0 block"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
            <div class="px-4 py-2.5 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 flex items-center gap-2">
              <i class="fa-solid fa-location-dot text-ruby-700 shrink-0"></i>
              <span>626/8 đường 2 tháng 9, Phường Hòa Cường, TP Đà Nẵng</span>
            </div>
          </div>

          <!-- FANPAGE FACEBOOK ĐƯA RA NGOÀI TRANG CHỦ (5 cột PC) -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between bg-white">
              <div class="flex items-center gap-2">
                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                <h3 class="text-xs sm:text-sm font-bold text-slate-800 uppercase">Fanpage Facebook Chính Thức</h3>
              </div>
              <a
                href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Ruby%20Transport"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap"
              >
                Theo dõi
              </a>
            </div>

            <!-- Giao diện nhúng Fanpage chuẩn đẹp, luôn hiển thị ổn định trên mọi trình duyệt -->
            <div class="flex-1 flex flex-col">
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-36 sm:h-40 w-full overflow-hidden bg-slate-900">
                <img
                  src="https://lh3.googleusercontent.com/d/1a9I5XCAquVb547LIrDsR6XMX4p57MUsq"
                  alt="Ảnh bìa Fanpage Ruby Transport"
                  class="w-full h-full object-cover opacity-80"
                  onerror="handleDriveImgError(this, '1a9I5XCAquVb547LIrDsR6XMX4p57MUsq', 'FANPAGE RUBY TRANSPORT')"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/85 via-black/35 to-transparent"></div>
                <div class="absolute bottom-3 left-3.5 right-3.5 flex items-center gap-3">
                  <div class="w-12 h-12 rounded-lg bg-white p-1 shadow-md shrink-0 flex items-center justify-center border border-slate-200">
                    <img
                      src="https://lh3.googleusercontent.com/d/1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk"
                      alt="Avatar Fanpage Ruby Transport"
                      class="w-full h-full object-contain"
                      onerror="handleDriveImgError(this, '1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk', 'RT')"
                    />
                  </div>
                  <div class="min-w-0 text-white">
                    <p class="text-sm font-bold leading-tight truncate">CÔNG TY TNHH RUBY TRANSPORT</p>
                    <p class="text-[11px] text-slate-200 mt-0.5">Dịch vụ Vận tải &amp; Logistics Đà Nẵng</p>
                  </div>
                </div>
              </div>

              <!-- Nội dung cập nhật mới trên Fanpage -->
              <div class="p-4 flex-1 flex flex-col justify-between space-y-3.5">
                <div class="space-y-2.5 text-xs text-slate-600">
                  <div class="p-3 rounded-lg bg-slate-50 border border-slate-200">
                    <p class="font-semibold text-slate-800 mb-1">Cập nhật lịch xe Bắc – Trung – Nam hằng ngày</p>
                    <p class="leading-relaxed">
                      Ruby Transport nhận ghép hàng lẻ, bao nguyên xe tải 1.5T–15T, vận chuyển container và máy móc siêu trường siêu trọng xuất phát từ Đà Nẵng đi toàn quốc.
                    </p>
                  </div>
                  <div class="flex items-center justify-between text-[11.5px] text-slate-500 pt-1">
                    <span><i class="fa-solid fa-phone text-ruby-700 mr-1"></i>0935.112.900</span>
                    <span><i class="fa-solid fa-globe text-ruby-700 mr-1"></i>rubytransport.com</span>
                  </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5 pt-1">
                  <a
                    href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Ruby%20Transport"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="py-2 px-3 bg-[#1877F2] hover:bg-[#1664cc] text-white text-xs font-semibold rounded-lg flex items-center justify-center gap-1.5 transition"
                  >
                    <i class="fa-brands fa-facebook"></i>
                    <span>Thích Trang</span>
                  </a>
                  <a
                    href="https://zalo.me/0935112900"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="py-2 px-3 bg-ruby-700 hover:bg-ruby-800 text-white text-xs font-semibold rounded-lg flex items-center justify-center gap-1.5 transition"
                  >
                    <i class="fa-solid fa-comment-dots"></i>
                    <span>Nhắn Tin Ngay</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================
         FOOTER CHUẨN FLATSOME (3 CỘT ĐƠN GIẢN, DỄ DỰNG LẠI TRÊN UX BUILDER)
         ============================================================ -->
    <footer class="bg-slate-900 text-slate-300 border-t-4 border-ruby-700">
      <div class="rt-container py-8 sm:py-10">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 sm:gap-8">
          <!-- Cột 1: Thông tin công ty -->
          <div class="space-y-3">
            <div class="flex items-center gap-2.5">
              <div class="bg-white rounded-lg p-1.5 shrink-0">
                <img
                  src="https://lh3.googleusercontent.com/d/1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk"
                  alt="Logo Ruby Transport Footer"
                  class="h-8 w-auto object-contain"
                  onerror="handleDriveImgError(this, '1K1swJ-L2Z2FBxnzycBLnsoaGotNgNrJk', 'RUBY')"
                />
              </div>
              <div>
                <h3 class="text-sm font-extrabold text-white uppercase">CÔNG TY TNHH RUBY TRANSPORT</h3>
                <p class="text-[11px] text-slate-400">MST: 0402196169</p>
              </div>
            </div>
            <p class="text-xs leading-relaxed text-slate-400">
              Đơn vị chuyên cung cấp dịch vụ vận tải Bắc Nam, vận chuyển hàng hóa, xe tải chở hàng, container, hàng siêu trường siêu trọng và chuyển nhà – kho xưởng trọn gói uy tín tại Đà Nẵng.
            </p>
          </div>

          <!-- Cột 2: Danh mục dịch vụ -->
          <div>
            <h4 class="text-xs sm:text-sm font-bold text-white uppercase tracking-wide mb-3 pb-2 border-b border-slate-700">
              Dịch Vụ Chính
            </h4>
            <ul class="space-y-1.5 text-xs list-none m-0 p-0">
              <li><a href="#dich-vu" onclick="selectServiceFilter('bac-nam')" class="hover:text-white transition">Dịch vụ Vận tải Bắc Nam</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFilter('hang-hoa')" class="hover:text-white transition">Dịch vụ vận chuyển hàng hoá</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFilter('sieu-truong')" class="hover:text-white transition">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFilter('xe-tai')" class="hover:text-white transition">Dịch vụ xe tải chở hàng</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFilter('container')" class="hover:text-white transition">Vận chuyển container</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFilter('chuyen-nha')" class="hover:text-white transition">Dịch vụ chuyển nhà trọn gói</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFilter('kho-xuong')" class="hover:text-white transition">Dịch vụ chuyển kho xưởng trọn gói</a></li>
            </ul>
          </div>

          <!-- Cột 3: Thông tin liên hệ -->
          <div>
            <h4 class="text-xs sm:text-sm font-bold text-white uppercase tracking-wide mb-3 pb-2 border-b border-slate-700">
              Thông Tin Liên Hệ
            </h4>
            <ul class="space-y-2 text-xs list-none m-0 p-0">
              <li class="flex items-start gap-2">
                <i class="fa-solid fa-location-dot text-ruby-500 mt-0.5 shrink-0"></i>
                <span>626/8 đường 2 tháng 9, Phường Hòa Cường, TP Đà Nẵng</span>
              </li>
              <li class="flex items-center gap-2">
                <i class="fa-solid fa-phone text-ruby-500 shrink-0"></i>
                <span>Hotline: <a href="tel:0935112900" class="text-white font-bold hover:text-amber-300">0935.112.900</a></span>
              </li>
              <li class="flex items-center gap-2">
                <i class="fa-solid fa-globe text-ruby-500 shrink-0"></i>
                <span>Website: <a href="#trang-chu" class="text-white hover:underline">rubytransport.com</a></span>
              </li>
              <li class="flex items-center gap-2">
                <i class="fa-solid fa-clock text-ruby-500 shrink-0"></i>
                <span>Làm việc: Thứ 2 – Chủ Nhật (24/7)</span>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Bản quyền dưới cùng -->
      <div class="bg-slate-950 py-3 border-t border-slate-800 text-center text-[11.5px] text-slate-400 px-3 pb-16 sm:pb-3">
        © 2027 CÔNG TY TNHH RUBY TRANSPORT — rubytransport.com. All rights reserved.
      </div>
    </footer>

    <!-- ============================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích tối ưu cả máy tính (cột nổi bên phải) và điện thoại (thanh gọn dưới cùng / góc phải)
         ============================================================ -->
    <!-- Bản Máy tính & Tablet: Cột nút nổi bên phải màn hình -->
    <div class="hidden sm:flex fixed right-4 bottom-6 z-50 flex-col gap-2.5">
      <a
        href="https://zalo.me/0935112900"
        target="_blank"
        rel="noopener noreferrer"
        class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054cc] text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
        aria-label="Liên hệ Zalo Ruby Transport"
      >
        <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
        <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
      </a>

      <a
        href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Ruby%20Transport"
        target="_blank"
        rel="noopener noreferrer"
        class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145dbf] text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
        aria-label="Fanpage Facebook Ruby Transport"
      >
        <i class="fa-brands fa-facebook-f w-6 h-6 rounded-full bg-white text-[#1877F2] text-xs flex items-center justify-center"></i>
        <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
      </a>

      <a
        href="tel:0935112900"
        class="pulse-hotline flex items-center gap-2 bg-ruby-700 hover:bg-ruby-800 text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
        aria-label="Gọi Hotline 0935.112.900"
      >
        <i class="fa-solid fa-phone-volume w-6 h-6 rounded-full bg-white text-ruby-700 text-xs flex items-center justify-center"></i>
        <span class="text-xs font-bold whitespace-nowrap">0935.112.900</span>
      </a>
    </div>

    <!-- Bản Điện thoại: Thanh liên hệ nhanh cố định đáy màn hình, chia 3 nút đều không tràn viền -->
    <div class="sm:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-lg px-2 py-1.5">
      <div class="grid grid-cols-3 gap-1.5">
        <a
          href="https://zalo.me/0935112900"
          target="_blank"
          rel="noopener noreferrer"
          class="py-2 px-1 bg-[#0068FF] text-white rounded-lg text-[11px] font-bold flex items-center justify-center gap-1"
        >
          <span class="px-1 py-0.5 bg-white text-[#0068FF] rounded text-[9px] font-extrabold leading-none">Zalo</span>
          <span>Zalo</span>
        </a>
        <a
          href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Ruby%20Transport"
          target="_blank"
          rel="noopener noreferrer"
          class="py-2 px-1 bg-[#1877F2] text-white rounded-lg text-[11px] font-bold flex items-center justify-center gap-1"
        >
          <i class="fa-brands fa-facebook text-xs"></i>
          <span>Facebook</span>
        </a>
        <a
          href="tel:0935112900"
          class="pulse-hotline py-2 px-1 bg-ruby-700 text-white rounded-lg text-[11px] font-bold flex items-center justify-center gap-1"
        >
          <i class="fa-solid fa-phone text-[11px]"></i>
          <span>0935.112.900</span>
        </a>
      </div>
    </div>

    <!-- ============================================================
         MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT
         ============================================================ -->
    <div id="detailModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5" role="dialog" aria-modal="true">
      <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-slate-200">
        <div class="sticky top-0 bg-white border-b border-slate-200 px-4 py-3 flex items-center justify-between gap-2 z-10">
          <h3 id="modalTitle" class="text-sm sm:text-base font-bold text-ruby-700 leading-snug"></h3>
          <button type="button" onclick="closeDetailModal()" aria-label="Đóng cửa sổ" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center shrink-0">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>
        <div class="p-4 sm:p-5 space-y-4">
          <img id="modalImage" src="" alt="" class="w-full aspect-[16/9] object-cover rounded-lg border border-slate-200" />
          <div id="modalBody" class="text-xs sm:text-sm text-slate-700 leading-relaxed space-y-2.5"></div>
          <div class="pt-2 border-t border-slate-200 flex flex-wrap items-center justify-end gap-2">
            <button type="button" onclick="closeDetailModal()" class="px-4 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold rounded-lg transition">Đóng</button>
            <button type="button" id="modalQuoteBtn" class="px-4 py-2 bg-ruby-700 hover:bg-ruby-800 text-white text-xs sm:text-sm font-semibold rounded-lg transition">Nhận Báo Giá Dịch Vụ Này</button>
          </div>
        </div>
      </div>
    </div>

  </div>

  <!-- ============================================================
       JAVASCRIPT: QUẢN LÝ DỮ LIỆU, BANNER TRƯỢT PHẢI 3 GIÂY,
       LỌC DỊCH VỤ, TÌM KIẾM, FORM BÁO GIÁ & MODAL
       ============================================================ -->
  <script>
    /* Hàm dự phòng ảnh Google Drive đảm bảo luôn hiển thị tốt */
    function handleDriveImgError(img, driveId, fallbackLabel) {
      const step = parseInt(img.dataset.errStep || '0', 10);
      if (step === 0 && driveId) {
        img.dataset.errStep = '1';
        img.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1200';
      } else if (step === 1 && driveId) {
        img.dataset.errStep = '2';
        img.src = 'https://drive.google.com/uc?export=view&id=' + driveId;
      } else {
        img.onerror = null;
        img.src = 'https://placehold.co/800x600/991B1B/FFFFFF?text=' + encodeURIComponent(fallbackLabel || 'Ruby Transport');
      }
    }

    /* ============================================================
       DỮ LIỆU 7 DỊCH VỤ CHÍNH (ĐÚNG TÊN & ẢNH GOOGLE DRIVE CUNG CẤP)
       ============================================================ */
    const SERVICES_DATA = [
      {
        id: 'bac-nam',
        title: 'Dịch vụ Vận tải Bắc Nam',
        driveId: '152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj',
        priceText: 'Liên hệ báo giá',
        shortDesc: 'Vận chuyển hàng lẻ, hàng ghép và nguyên chuyến tuyến Đà Nẵng – Hà Nội – TP.HCM chạy mỗi ngày.',
        details: [
          'Lịch xe xuất bến liên tục 2–3 chuyến/ngày từ kho Đà Nẵng đi hai đầu Bắc – Nam.',
          'Nhận đa dạng mặt hàng: hàng tiêu dùng, vật liệu xây dựng, thiết bị điện máy, hàng pallet, hàng sản xuất công nghiệp.',
          'Hỗ trợ giao nhận tận nơi, miễn phí lưu kho và bốc xếp tại bãi xe Ruby Transport.'
        ]
      },
      {
        id: 'hang-hoa',
        title: 'Dịch vụ vận chuyển hàng hoá',
        driveId: '1a9I5XCAquVb547LIrDsR6XMX4p57MUsq',
        priceText: 'Liên hệ báo giá',
        shortDesc: 'Giải pháp vận chuyển hàng hóa liên tỉnh và nội thành linh hoạt, tối ưu chi phí cho doanh nghiệp.',
        details: [
          'Đáp ứng mọi nhu cầu gửi hàng từ vài chục kg đến hàng chục tấn với hợp đồng và hóa đơn VAT đầy đủ.',
          'Đóng gói, chằng buộc cẩn thận theo tiêu chuẩn an toàn hàng hóa.',
          'Cập nhật lộ trình thường xuyên giúp chủ hàng chủ động kế hoạch nhập xuất kho.'
        ]
      },
      {
        id: 'sieu-truong',
        title: 'Dịch vụ Vận chuyển hàng siêu trường, siêu trọng',
        driveId: '1odnJrdEFVinkJyw3Ew5NU4B0F-TlLTJG',
        priceText: 'Khảo sát & báo giá',
        shortDesc: 'Chuyên chở máy móc công trình, kết cấu thép, bồn công nghiệp và thiết bị quá khổ quá tải.',
        details: [
          'Hệ thống sơ mi rơ moóc lùn, moóc sàn, xe cẩu tự hành chuyên dụng đạt chuẩn đăng kiểm.',
          'Khảo sát thực địa cung đường, xin giấy phép lưu hành đặc biệt đúng quy định pháp luật.',
          'Đội ngũ kỹ thuật giám sát cẩu hạ, gia cố an toàn tuyệt đối suốt hành trình.'
        ]
      },
      {
        id: 'xe-tai',
        title: 'Dịch vụ xe tải chở hàng',
        driveId: '1kefuO2zkgpTuD0GblMeMJygZB127IMA9',
        priceText: 'Từ 450.000đ / chuyến',
        shortDesc: 'Cho thuê xe tải thùng kín, thùng bạt từ 500kg đến 15 tấn phục vụ chở hàng nhanh tại Đà Nẵng.',
        details: [
          'Đa dạng kích thước thùng xe phù hợp đi nội thành, kiệt hẻm hoặc khu công nghiệp.',
          'Điều xe nhanh trong vòng 30 phút kể từ khi xác nhận đặt chuyến.',
          'Có tùy chọn thuê kèm đội bốc xếp chuyên nghiệp theo giờ hoặc theo chuyến.'
        ]
      },
      {
        id: 'container',
        title: 'Vận chuyển container',
        driveId: '1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp',
        priceText: 'Liên hệ báo giá',
        shortDesc: 'Kéo container 20ft, 40ft, container lạnh, flat rack từ Cảng Tiên Sa đi các KCN và toàn quốc.',
        details: [
          'Đội đầu kéo công suất lớn hoạt động 24/7 tại khu vực cảng biển miền Trung và tuyến Bắc Nam.',
          'Phối hợp giao nhận container đúng giờ cắt máng, hạn chế tối đa phí lưu bãi DEM/DET.',
          'Theo dõi định vị GPS trực tuyến từng đầu xe đảm bảo minh bạch và đúng hẹn.'
        ]
      },
      {
        id: 'chuyen-nha',
        title: 'Dịch vụ chuyển nhà trọn gói',
        driveId: '1TcbFoZZpGEPdi00neyy4SLBFirHGIaPx',
        priceText: 'Trọn gói tiết kiệm',
        shortDesc: 'Tháo lắp nội thất, đóng gói thùng carton, bọc màng PE chống trầy và sắp xếp gọn gàng tại nhà mới.',
        details: [
          'Cung cấp đầy đủ vật tư đóng gói: thùng carton 5 lớp, xốp nổ, màng PE, băng keo chuyên dụng.',
          'Nhân viên kỹ thuật tháo lắp điều hòa, máy giặt, giường tủ, thiết bị điện tử cẩn thận.',
          'Cam kết bồi thường 100% giá trị tài sản nếu xảy ra hư hỏng trong quá trình vận chuyển.'
        ]
      },
      {
        id: 'kho-xuong',
        title: 'Dịch vụ chuyển kho xưởng trọn gói',
        driveId: '1c2rBcjvbaSavpVXHNUyqTm-wIvCgWFH7',
        priceText: 'Khảo sát miễn phí',
        shortDesc: 'Di dời máy móc nhà xưởng, kệ kho, hàng tồn kho nhanh chóng không làm gián đoạn sản xuất.',
        details: [
          'Lập phương án thi công chi tiết theo từng khu vực: máy móc nặng, dây chuyền, văn phòng và hàng hóa.',
          'Trang bị đầy đủ xe nâng, xe cẩu, pa-lăng, rùa đẩy chuyên dụng cho thiết bị công nghiệp.',
          'Đảm bảo tiến độ bàn giao mặt bằng đúng thời hạn hợp đồng.'
        ]
      }
    ];

    /* ============================================================
       DỮ LIỆU 4 BÀI VIẾT TIN TỨC (ĐÚNG 4 ẢNH GOOGLE DRIVE CUNG CẤP)
       ============================================================ */
    const NEWS_DATA = [
      {
        id: 'news-1',
        category: 'kinh-nghiem',
        categoryLabel: 'Kinh nghiệm vận tải',
        date: '15/12/2026',
        title: 'Kinh nghiệm chọn xe tải vận chuyển hàng Bắc Nam an toàn, tiết kiệm',
        driveId: '1GIp7kdWI8m7_pEpz_Z-9tkNKOEA-L4Zr',
        excerpt: 'Hướng dẫn cách tính khối lượng hàng ghép và chọn loại thùng xe phù hợp để tối ưu chi phí vận tải đường dài.',
        content: [
          'Khi gửi hàng hóa đường dài từ Đà Nẵng đi Hà Nội hoặc TP.HCM, việc phân loại hàng nặng (tính theo kg/tấn) và hàng nhẹ cồng kềnh (tính theo mét khối) giúp doanh nghiệp dự toán cước chính xác nhất.',
          'Ngoài ra, lựa chọn đơn vị có kho bãi chính chủ và lịch xe xuất bến cố định như Ruby Transport sẽ giúp rút ngắn thời gian giao hàng, tránh trung chuyển qua nhiều đầu mối gây trầy xước hàng hóa.'
        ]
      },
      {
        id: 'news-2',
        category: 'tin-tuyen',
        categoryLabel: 'Lịch trình & Cước phí',
        date: '20/12/2026',
        title: 'Quy trình vận chuyển hàng siêu trường, siêu trọng đúng quy chuẩn an toàn',
        driveId: '1Cam_LnbPrGHyBcraIeHdJVhOUYr5bPE3',
        excerpt: 'Những lưu ý quan trọng về khảo sát tuyến đường, chọn rơ moóc lùn và giấy phép lưu hành cho thiết bị quá khổ.',
        content: [
          'Hàng siêu trường, siêu trọng là các kiện hàng không thể tháo rời có kích thước hoặc trọng lượng vượt chuẩn quy định. Quá trình vận chuyển đòi hỏi phải khảo sát kỹ cầu đường, tĩnh không dây điện và bán kính cua.',
          'Ruby Transport luôn kiểm tra kỹ thuật chằng buộc, bố trí xe hộ tống khi cần thiết và hoàn thiện đầy đủ giấy phép lưu hành để hàng hóa đến công trường đúng kế hoạch.'
        ]
      },
      {
        id: 'news-3',
        category: 'giai-phap',
        categoryLabel: 'Giải pháp kho xưởng',
        date: '26/12/2026',
        title: '5 bước lập kế hoạch chuyển kho xưởng trọn gói không gián đoạn sản xuất',
        driveId: '1sF5m0HRc_ViwrlhQJl_P3DjMtk_3rUS9',
        excerpt: 'Cách kiểm kê tài sản, đánh mã khu vực và điều phối xe nâng – xe tải giúp di dời nhà xưởng nhanh gọn.',
        content: [
          'Di dời kho xưởng là hạng mục lớn cần có sự phối hợp nhịp nhàng giữa doanh nghiệp và đơn vị vận tải. Việc phân nhóm máy móc, tháo dỡ hệ thống kệ kho và dán nhãn theo sơ đồ kho mới giúp tiết kiệm đến 40% thời gian lắp đặt.',
          'Đội ngũ Ruby Transport trực tiếp khảo sát miễn phí tại Đà Nẵng và các KCN lân cận để đề xuất phương án nhân lực, xe cẩu và tiến độ tối ưu nhất.'
        ]
      },
      {
        id: 'news-4',
        category: 'kinh-nghiem',
        categoryLabel: 'Kinh nghiệm vận tải',
        date: '30/12/2026',
        title: 'Checklist đóng gói đồ đạc khi sử dụng dịch vụ chuyển nhà trọn gói Đà Nẵng',
        driveId: '1yVINs1BNg7dOgWZHmMinW35y8wIBbfo3',
        excerpt: 'Bí quyết phân loại đồ dễ vỡ, thiết bị điện tử và sắp xếp thời gian chuyển nhà nhanh chóng trong ngày.',
        content: [
          'Trước ngày chuyển nhà, gia chủ nên tách riêng giấy tờ quan trọng và đồ dùng cá nhân thiết yếu. Các thiết bị như tủ lạnh, máy giặt cần được ngắt điện và xả nước trước vài tiếng để đảm bảo an toàn.',
          'Với dịch vụ chuyển nhà trọn gói của Ruby Transport, toàn bộ khâu bọc lót, tháo lắp giường tủ và bốc xếp đều được đội ngũ chuyên nghiệp thực hiện gọn gàng, sạch sẽ.'
        ]
      }
    ];

    /* ============================================================
       RENDER LƯỚI DỊCH VỤ (CHUẨN FLATSOME: 2 CỘT MOBILE, CHỮ NHỎ ĐỦ CHỮ)
       ============================================================ */
    let currentServiceFilter = 'all';
    let currentSearchQuery = '';

    function renderServices() {
      const grid = document.getElementById('servicesGrid');
      const statusBanner = document.getElementById('searchStatusBanner');
      const statusText = document.getElementById('searchStatusText');

      const q = currentSearchQuery.trim().toLowerCase();
      const filtered = SERVICES_DATA.filter((item) => {
        const matchCat = currentServiceFilter === 'all' || item.id === currentServiceFilter;
        const matchQuery = !q || item.title.toLowerCase().includes(q) || item.shortDesc.toLowerCase().includes(q);
        return matchCat && matchQuery;
      });

      if (q) {
        statusBanner.classList.remove('hidden');
        statusText.textContent = 'Tìm thấy ' + filtered.length + ' dịch vụ cho từ khóa "' + currentSearchQuery + '"';
      } else {
        statusBanner.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-2 md:col-span-3 lg:col-span-4 text-center py-8 bg-slate-50 rounded-xl border border-slate-200">
            <p class="text-sm text-slate-600 mb-2">Không tìm thấy dịch vụ phù hợp.</p>
            <button type="button" onclick="resetSearch()" class="px-4 py-1.5 bg-ruby-700 text-white text-xs font-semibold rounded-lg">Xem tất cả dịch vụ</button>
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map((service) => `
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md hover:border-ruby-200 transition flex flex-col">
          <div class="w-full aspect-[4/3] overflow-hidden bg-slate-100 cursor-pointer" onclick="openServiceModal('${service.id}')">
            <img
              src="https://lh3.googleusercontent.com/d/${service.driveId}"
              alt="${service.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleDriveImgError(this, '${service.driveId}', '${service.title}')"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between text-center">
            <div>
              <!-- Tên sản phẩm/dịch vụ chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không bị cắt chữ -->
              <h3
                onclick="openServiceModal('${service.id}')"
                class="text-[12.5px] sm:text-[13.5px] font-semibold text-slate-800 group-hover:text-ruby-700 leading-snug break-words whitespace-normal cursor-pointer transition"
              >
                ${service.title}
              </h3>
              <p class="mt-1.5 text-[11.5px] sm:text-xs font-bold text-ruby-700">
                ${service.priceText}
              </p>
            </div>
            <div class="mt-2.5 pt-2 border-t border-slate-100 flex items-center justify-center gap-1.5">
              <button
                type="button"
                onclick="openServiceModal('${service.id}')"
                class="flex-1 py-1.5 px-2 bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] sm:text-xs font-semibold rounded-lg transition"
              >
                Chi tiết
              </button>
              <button
                type="button"
                onclick="prefillQuote('${service.title}')"
                class="flex-1 py-1.5 px-2 bg-ruby-700 hover:bg-ruby-800 text-white text-[11px] sm:text-xs font-semibold rounded-lg transition"
              >
                Báo giá
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function selectServiceFilter(filterId) {
      currentServiceFilter = filterId;
      document.querySelectorAll('.service-filter-btn').forEach((btn) => {
        const isActive = btn.dataset.filter === filterId;
        btn.className = isActive
          ? 'service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold whitespace-nowrap bg-ruby-700 text-white transition'
          : 'service-filter-btn px-2.5 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition';
      });
      renderServices();
    }

    function resetSearch() {
      currentSearchQuery = '';
      currentServiceFilter = 'all';
      document.getElementById('headerSearchInput').value = '';
      selectServiceFilter('all');
    }

    /* ============================================================
       RENDER DANH MỤC BÀI VIẾT & TIN TỨC
       ============================================================ */
    let currentNewsCategory = 'all';

    function renderNews() {
      const grid = document.getElementById('newsGrid');
      const filtered = NEWS_DATA.filter((post) => currentNewsCategory === 'all' || post.category === currentNewsCategory);

      grid.innerHTML = filtered.map((post) => `
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition flex flex-col">
          <div class="w-full aspect-[4/3] overflow-hidden bg-slate-100 cursor-pointer" onclick="openNewsModal('${post.id}')">
            <img
              src="https://lh3.googleusercontent.com/d/${post.driveId}"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleDriveImgError(this, '${post.driveId}', 'TIN TUC RUBY TRANSPORT')"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10.5px] text-ruby-700 font-semibold mb-1">${post.categoryLabel} · ${post.date}</p>
              <h3
                onclick="openNewsModal('${post.id}')"
                class="text-[12.5px] sm:text-[13.5px] font-bold text-slate-800 group-hover:text-ruby-700 leading-snug break-words cursor-pointer transition"
              >
                ${post.title}
              </h3>
              <p class="hidden sm:block mt-1.5 text-xs text-slate-600 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
            <button
              type="button"
              onclick="openNewsModal('${post.id}')"
              class="mt-2.5 inline-flex items-center gap-1 text-[11.5px] font-semibold text-ruby-700 hover:underline self-start"
            >
              <span>Đọc tiếp</span>
              <i class="fa-solid fa-arrow-right text-[10px]"></i>
            </button>
          </div>
        </article>
      `).join('');
    }

    /* ============================================================
       BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY (SMOOTH RIGHT SLIDE)
       ============================================================ */
    const bannerSlides = Array.from(document.querySelectorAll('#heroBanner .rt-slide'));
    const bannerDots = Array.from(document.querySelectorAll('.banner-dot'));
    let activeSlideIndex = 0;
    let bannerTimer = null;
    let isBannerAnimating = false;

    function initBannerSlides() {
      bannerSlides.forEach((slide, idx) => {
        slide.style.transition = 'none';
        slide.style.transform = idx === 0 ? 'translateX(0%)' : 'translateX(-100%)';
        slide.style.zIndex = idx === 0 ? '2' : '1';
      });
      updateBannerDots();
    }

    function updateBannerDots() {
      bannerDots.forEach((dot, idx) => {
        dot.classList.toggle('bg-white', idx === activeSlideIndex);
        dot.classList.toggle('w-6', idx === activeSlideIndex);
        dot.classList.toggle('bg-white/45', idx !== activeSlideIndex);
        dot.classList.toggle('w-2.5', idx !== activeSlideIndex);
      });
    }

    /* direction: 'right' -> ảnh trượt sang phải (slide mới đi từ trái vào, slide cũ trượt sang phải) */
    function goToSlide(targetIndex, direction = 'right') {
      if (isBannerAnimating || targetIndex === activeSlideIndex) return;
      isBannerAnimating = true;

      const currentSlide = bannerSlides[activeSlideIndex];
      const nextSlide = bannerSlides[targetIndex];

      const enterFrom = direction === 'right' ? '-100%' : '100%';
      const exitTo = direction === 'right' ? '100%' : '-100%';

      nextSlide.style.transition = 'none';
      nextSlide.style.transform = 'translateX(' + enterFrom + ')';
      nextSlide.style.zIndex = '3';
      currentSlide.style.zIndex = '2';

      /* Force reflow để kích hoạt animation mượt */
      void nextSlide.offsetWidth;

      nextSlide.style.transition = 'transform 0.75s cubic-bezier(0.25, 0.8, 0.25, 1)';
      currentSlide.style.transition = 'transform 0.75s cubic-bezier(0.25, 0.8, 0.25, 1)';

      nextSlide.style.transform = 'translateX(0%)';
      currentSlide.style.transform = 'translateX(' + exitTo + ')';

      activeSlideIndex = targetIndex;
      updateBannerDots();

      setTimeout(() => {
        bannerSlides.forEach((s, i) => {
          if (i !== activeSlideIndex) {
            s.style.transition = 'none';
            s.style.transform = 'translateX(-100%)';
            s.style.zIndex = '1';
          }
        });
        isBannerAnimating = false;
      }, 780);
    }

    function nextBannerRight() {
      const nextIndex = (activeSlideIndex + 1) % bannerSlides.length;
      goToSlide(nextIndex, 'right');
    }

    function prevBannerLeft() {
      const prevIndex = (activeSlideIndex - 1 + bannerSlides.length) % bannerSlides.length;
      goToSlide(prevIndex, 'left');
    }

    function startBannerAutoSlide() {
      stopBannerAutoSlide();
      bannerTimer = setInterval(nextBannerRight, 3000);
    }

    function stopBannerAutoSlide() {
      if (bannerTimer) {
        clearInterval(bannerTimer);
        bannerTimer = null;
      }
    }

    /* ============================================================
       MODAL CHI TIẾT & ĐĂNG KÝ BÁO GIÁ
       ============================================================ */
    function openServiceModal(serviceId) {
      const item = SERVICES_DATA.find((s) => s.id === serviceId);
      if (!item) return;

      document.getElementById('modalTitle').textContent = item.title;
      const img = document.getElementById('modalImage');
      img.dataset.errStep = '0';
      img.src = 'https://lh3.googleusercontent.com/d/' + item.driveId;
      img.alt = item.title;
      img.onerror = function () { handleDriveImgError(this, item.driveId, item.title); };

      document.getElementById('modalBody').innerHTML = `
        <p class="font-medium text-slate-800">${item.shortDesc}</p>
        <ul class="list-disc pl-5 space-y-1.5 text-slate-700">
          ${item.details.map((line) => '<li>' + line + '</li>').join('')}
        </ul>
        <div class="p-3 bg-ruby-50 rounded-lg border border-ruby-100 text-xs text-ruby-900">
          <strong>Hotline tư vấn 24/7:</strong> 0935.112.900 — CÔNG TY TNHH RUBY TRANSPORT (626/8 đường 2 tháng 9, Phường Hòa Cường, TP Đà Nẵng).
        </div>
      `;

      const quoteBtn = document.getElementById('modalQuoteBtn');
      quoteBtn.classList.remove('hidden');
      quoteBtn.onclick = function () {
        closeDetailModal();
        prefillQuote(item.title);
      };

      document.getElementById('detailModal').classList.remove('hidden');
    }

    function openNewsModal(newsId) {
      const post = NEWS_DATA.find((p) => p.id === newsId);
      if (!post) return;

      document.getElementById('modalTitle').textContent = post.title;
      const img = document.getElementById('modalImage');
      img.dataset.errStep = '0';
      img.src = 'https://lh3.googleusercontent.com/d/' + post.driveId;
      img.alt = post.title;
      img.onerror = function () { handleDriveImgError(this, post.driveId, 'TIN TUC'); };

      document.getElementById('modalBody').innerHTML = `
        <p class="text-xs font-semibold text-ruby-700">${post.categoryLabel} · Đăng ngày ${post.date}</p>
        ${post.content.map((p) => '<p>' + p + '</p>').join('')}
      `;

      const quoteBtn = document.getElementById('modalQuoteBtn');
      quoteBtn.classList.remove('hidden');
      quoteBtn.onclick = function () {
        closeDetailModal();
        prefillQuote('Dịch vụ Vận tải Bắc Nam');
      };

      document.getElementById('detailModal').classList.remove('hidden');
    }

    function closeDetailModal() {
      document.getElementById('detailModal').classList.add('hidden');
    }

    function prefillQuote(serviceName) {
      const selectEl = document.getElementById('quoteService');
      if (selectEl) {
        selectEl.value = serviceName;
      }
      const formSection = document.getElementById('bao-gia-form');
      if (formSection) {
        formSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
      setTimeout(() => {
        const nameInput = document.getElementById('quoteName');
        if (nameInput) nameInput.focus();
      }, 450);
    }

    /* ============================================================
       ĐIỀU KHIỂN MENU DROPDOWN ĐIỆN THOẠI & MÁY TÍNH
       ============================================================ */
    const mobileDrawerMenu = document.getElementById('mobileDrawerMenu');
    const mobileMenuToggle = document.getElementById('mobileMenuToggle');
    const mobileBarDropdownBtn = document.getElementById('mobileBarDropdownBtn');
    const mobileMenuIcon = document.getElementById('mobileMenuIcon');

    function toggleMobileMenu() {
      const isHidden = mobileDrawerMenu.classList.contains('hidden');
      mobileDrawerMenu.classList.toggle('hidden');
      mobileMenuToggle.setAttribute('aria-expanded', String(isHidden));
      mobileMenuIcon.className = isHidden ? 'fa-solid fa-xmark text-sm' : 'fa-solid fa-bars text-sm';
    }

    function closeMobileMenu() {
      mobileDrawerMenu.classList.add('hidden');
      mobileMenuToggle.setAttribute('aria-expanded', 'false');
      mobileMenuIcon.className = 'fa-solid fa-bars text-sm';
    }

    /* ============================================================
       KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
       ============================================================ */
    document.addEventListener('DOMContentLoaded', () => {
      /* Render dữ liệu ban đầu */
      renderServices();
      renderNews();

      /* Khởi động Banner trượt phải 3 giây */
      initBannerSlides();
      startBannerAutoSlide();

      const heroBanner = document.getElementById('heroBanner');
      heroBanner.addEventListener('mouseenter', stopBannerAutoSlide);
      heroBanner.addEventListener('mouseleave', startBannerAutoSlide);

      document.getElementById('bannerNextBtn').addEventListener('click', () => {
        nextBannerRight();
        startBannerAutoSlide();
      });
      document.getElementById('bannerPrevBtn').addEventListener('click', () => {
        prevBannerLeft();
        startBannerAutoSlide();
      });

      bannerDots.forEach((dot) => {
        dot.addEventListener('click', () => {
          const target = parseInt(dot.dataset.dot, 10);
          goToSlide(target, 'right');
          startBannerAutoSlide();
        });
      });

      /* Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner */
      let touchStartX = 0;
      heroBanner.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      heroBanner.addEventListener('touchend', (e) => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 35) {
          if (diff > 0) nextBannerRight();
          else prevBannerLeft();
          startBannerAutoSlide();
        }
      }, { passive: true });

      /* Sự kiện Menu điện thoại & Dropdown dịch vụ con */
      mobileMenuToggle.addEventListener('click', toggleMobileMenu);
      mobileBarDropdownBtn.addEventListener('click', toggleMobileMenu);

      document.getElementById('mobileSubServiceBtn').addEventListener('click', () => {
        const list = document.getElementById('mobileSubServiceList');
        const icon = document.getElementById('mobileSubServiceIcon');
        list.classList.toggle('hidden');
        icon.classList.toggle('rotate-180');
      });

      /* Dropdown máy tính hỗ trợ cả click lẫn hover */
      const desktopDropdown = document.getElementById('desktopServiceDropdown');
      const desktopBtn = document.getElementById('desktopServiceBtn');
      desktopBtn.addEventListener('click', (e) => {
        e.preventDefault();
        const open = desktopDropdown.classList.toggle('is-open');
        desktopBtn.setAttribute('aria-expanded', String(open));
      });
      document.addEventListener('click', (e) => {
        if (!desktopDropdown.contains(e.target)) {
          desktopDropdown.classList.remove('is-open');
          desktopBtn.setAttribute('aria-expanded', 'false');
        }
      });

      /* Sự kiện lọc dịch vụ */
      document.querySelectorAll('.service-filter-btn').forEach((btn) => {
        btn.addEventListener('click', () => selectServiceFilter(btn.dataset.filter));
      });

      /* Sự kiện lọc danh mục bài viết */
      document.querySelectorAll('.news-cat-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          currentNewsCategory = btn.dataset.newsCat;
          document.querySelectorAll('.news-cat-btn').forEach((b) => {
            const active = b.dataset.newsCat === currentNewsCategory;
            b.className = active
              ? 'news-cat-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold whitespace-nowrap bg-ruby-700 text-white transition'
              : 'news-cat-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-medium whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-ruby-50 hover:text-ruby-700 transition';
          });
          renderNews();
        });
      });

      /* Sự kiện thanh tìm kiếm ở Header */
      document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
        e.preventDefault();
        currentSearchQuery = document.getElementById('headerSearchInput').value;
        currentServiceFilter = 'all';
        renderServices();
        document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth', block: 'start' });
      });

      /* Xử lý Form yêu cầu báo giá */
      document.getElementById('quoteRequestForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('quoteName').value.trim();
        const phone = document.getElementById('quotePhone').value.trim();
        const service = document.getElementById('quoteService').value;
        const feedback = document.getElementById('quoteFeedback');

        if (!name || !phone) {
          feedback.className = 'rounded-lg p-3 text-xs sm:text-sm font-medium bg-red-50 text-red-700 border border-red-200';
          feedback.textContent = 'Vui lòng nhập đầy đủ họ tên và số điện thoại để Ruby Transport liên hệ báo giá.';
          return;
        }

        feedback.className = 'rounded-lg p-3 text-xs sm:text-sm font-medium bg-emerald-50 text-emerald-800 border border-emerald-200';
        feedback.innerHTML = '<strong>Đã gửi yêu cầu thành công!</strong> Cảm ơn <strong>' + name + '</strong>. Bộ phận điều vận Ruby Transport sẽ gọi lại số <strong>' + phone + '</strong> để báo giá <em>' + service + '</em> trong ít phút.';
        e.target.reset();
      });

      /* Đóng modal khi bấm ra vùng tối xung quanh */
      document.getElementById('detailModal').addEventListener('click', (e) => {
        if (e.target.id === 'detailModal') closeDetailModal();
      });
    });
  </script>
</body>
</html>
