<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Kiến Trúc & Xây Dựng GoHome Đà Nẵng | gohome.com</title>
  <meta name="description" content="Công ty TNHH MTV Kiến Trúc và Xây Dựng GoHome (gohome.com) - Chuyên thiết kế kiến trúc, nội thất, thi công phần thô và xây nhà trọn gói uy tín tại Đà Nẵng." />

  <!-- Meta Thumbnail Logo khi chia sẻ đường link website qua Zalo, Facebook, Messenger -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w256" />
  <link rel="apple-touch-icon" href="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w512" />
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Kiến Trúc & Xây Dựng GoHome - gohome.com" />
  <meta property="og:title" content="Kiến Trúc & Xây Dựng GoHome | Thiết Kế & Thi Công Trọn Gói Đà Nẵng" />
  <meta property="og:description" content="Thiết kế kiến trúc, nội thất, thi công nhà phố, biệt thự, căn hộ, văn phòng chuyên nghiệp tại Đà Nẵng. Hotline: 0984 93 23 90." />
  <meta property="og:url" content="https://gohome.com/" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w1200" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w1200" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Kiến Trúc & Xây Dựng GoHome | gohome.com" />
  <meta name="twitter:description" content="Chuyên thiết kế & thi công xây dựng trọn gói tại Đà Nẵng - Hotline: 0984 93 23 90." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w1200" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome cho icon giao diện chuẩn Flatsome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: 'var(--brand-primary)',
              dark: 'var(--brand-primary-dark)',
              light: 'var(--brand-primary-light)',
              navy: 'var(--brand-navy)',
              ink: '#1E293B',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ==========================================================================
       BIẾN MÀU CHỦ ĐẠO SANG TRỌNG ĐỒNG BỘ THEO LOGO GOHOME (Nâu Espresso & Vàng Đồng)
       ========================================================================== */
    :root {
      --brand-primary: #B86E1D;        /* Vàng đồng / Cam hổ phách chuẩn sắc logo GoHome */
      --brand-primary-dark: #935310;   /* Tông vàng đồng đậm khi hover */
      --brand-gold: #DDA13B;           /* Vàng ánh kim tạo điểm nhấn cao cấp */
      --brand-primary-light: #FCF6EC;  /* Nền kem ấm dịu mắt */
      --brand-navy: #1E1612;           /* Nâu Espresso đậm đồng bộ nền logo */
      --brand-surface: #FAF7F2;        /* Nền phụ màu kem kiến trúc tinh tế */
      --border-soft: #E8DFD3;
    }

    /* Đảm bảo tuyệt đối không tràn viền ngang, không lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100% !important;
      max-width: 100% !important;
      overflow-x: clip !important;
      font-family: 'Inter', sans-serif;
    }

    body {
      margin: 0 !important;
      padding: 0 !important;
      width: 100% !important;
      max-width: 100% !important;
      overflow-x: clip !important;
      background-color: #FFFFFF;
      color: #241D18;
      -webkit-font-smoothing: antialiased;
    }

    /* Container chuẩn FULL 98% chiều ngang màn hình máy tính, gọn đẹp trên điện thoại */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98% !important;
        max-width: 98% !important;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Đồng bộ tông màu ấm sang trọng cho toàn bộ các khối giao diện hiện có */
    .bg-\[\#1A2B3C\] {
      background-color: var(--brand-navy) !important;
    }
    .bg-\[\#142230\] {
      background-color: #16100D !important;
    }
    .text-\[\#1A2B3C\] {
      color: var(--brand-navy) !important;
    }
    .bg-\[\#C85A17\] {
      background-color: var(--brand-primary) !important;
    }
    .hover\:bg-\[\#A0440C\]:hover {
      background-color: var(--brand-primary-dark) !important;
    }
    .hover\:bg-\[\#C85A17\]:hover {
      background-color: var(--brand-primary) !important;
    }
    .text-\[\#C85A17\] {
      color: var(--brand-primary) !important;
    }
    .hover\:text-\[\#C85A17\]:hover {
      color: var(--brand-primary) !important;
    }
    .border-\[\#C85A17\] {
      border-color: var(--brand-primary) !important;
    }
    .hover\:border-\[\#C85A17\]:hover {
      border-color: var(--brand-primary) !important;
    }
    .bg-\[\#FFF6F0\] {
      background-color: var(--brand-primary-light) !important;
    }
    .hover\:bg-\[\#FFF6F0\]:hover {
      background-color: var(--brand-primary-light) !important;
    }
    .bg-slate-50 {
      background-color: var(--brand-surface) !important;
    }

    /* Menu danh mục 1 hàng ở tầng dưới Header - không tràn, không xuống dòng */
    .nav-link-item {
      white-space: nowrap;
      flex-shrink: 0;
      position: relative;
    }

    /* Chữ menu máy tính tự co giãn mượt theo bề rộng container, tuyệt đối không tràn trái/phải */
    .desktop-nav-bar {
      width: 100%;
      max-width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: nowrap;
      gap: 2px;
    }

    .desktop-nav-link {
      font-size: clamp(10.5px, 0.85vw, 12.5px);
      padding: 10px clamp(4px, 0.55vw, 10px);
      letter-spacing: 0.01em;
      white-space: nowrap;
      flex-shrink: 0;
    }

    /* Dropdown Flatsome mượt mà */
    .flatsome-dropdown-parent {
      position: relative;
    }
    .flatsome-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      pointer-events: none;
    }
    .flatsome-dropdown-parent:hover .flatsome-dropdown-menu,
    .flatsome-dropdown-parent:focus-within .flatsome-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      pointer-events: auto;
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder (Divider vàng đồng) */
    .section-title-bar {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 10px;
    }
    .section-title-bar::before,
    .section-title-bar::after {
      content: "";
      height: 2.5px;
      width: 48px;
      background: linear-gradient(90deg, var(--brand-primary), var(--brand-gold));
      border-radius: 999px;
      flex-shrink: 0;
    }
    @media (max-width: 640px) {
      .section-title-bar::before,
      .section-title-bar::after {
        width: 24px;
      }
    }

    /* ==========================================================================
       SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY - HIỂN THỊ FULL TRÀN ĐẸP MOBILE & PC
       ========================================================================== */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      border-radius: 10px;
      background-color: #1E1612;
      box-shadow: 0 12px 28px rgba(30, 22, 18, 0.14);
      border: 1px solid rgba(221, 161, 59, 0.28);
    }

    @media (max-width: 639px) {
      .hero-slider-wrapper {
        border-radius: 0;
        border-left: 0;
        border-right: 0;
      }
    }

    /* Xếp chồng CSS Grid giúp 2 banner luôn có kích thước bằng nhau tuyệt đối, không viền trắng hai bên */
    .hero-slides-grid {
      display: grid;
      grid-template-columns: 1fr;
      width: 100%;
    }

    .hero-slide {
      grid-area: 1 / 1 / 2 / 2;
      position: relative;
      width: 100%;
      aspect-ratio: 2 / 1;
      overflow: hidden;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
      z-index: 1;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Ảnh banner phủ full 100% khung banner, cân đối đúng tỷ lệ 2:1 không mất chữ & không khoảng trắng */
    .hero-slide-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
      display: block;
    }

    /* Nút lọc danh mục công trình (chữ nhỏ gọn, không xuống dòng tên danh mục) */
    .cat-filter-btn {
      white-space: nowrap;
      transition: all 0.2s ease;
    }
    .cat-filter-btn.active {
      background-color: var(--brand-primary);
      color: #FFFFFF;
      border-color: var(--brand-primary);
      box-shadow: 0 4px 12px rgba(184, 110, 29, 0.28);
    }

    /* Hiệu ứng card ảnh mượt chuẩn Flatsome */
    .project-card {
      box-shadow: 0 2px 10px rgba(30, 22, 18, 0.04);
    }
    .project-card:hover {
      box-shadow: 0 12px 26px rgba(30, 22, 18, 0.1);
      transform: translateY(-2px);
    }
    .project-card img {
      transition: transform 0.45s ease;
    }
    .project-card:hover img {
      transform: scale(1.05);
    }

    /* Hiệu ứng vòng tỏa sáng nổi bật cho nút Hotline */
    @keyframes pulseRing {
      0% { transform: scale(0.95); opacity: 0.8; }
      70% { transform: scale(1.26); opacity: 0; }
      100% { transform: scale(1.26); opacity: 0; }
    }
    .hotline-pulse::before {
      content: "";
      position: absolute;
      inset: -2px;
      border-radius: 9999px;
      background-color: #EF4444;
      animation: pulseRing 1.6s infinite;
      z-index: -1;
    }

    /* Đổ bóng rực rỡ cho cụm nút liên hệ nổi góc dưới bên phải */
    .float-btn-hotline {
      box-shadow: 0 8px 24px rgba(220, 38, 38, 0.55);
    }
    .float-btn-zalo {
      box-shadow: 0 8px 20px rgba(0, 104, 255, 0.45);
    }
    .float-btn-fb {
      box-shadow: 0 8px 20px rgba(24, 119, 242, 0.45);
    }

    /* Hiệu ứng rung nhẹ cho biểu tượng điện thoại */
    @keyframes iconRing {
      0%, 100% { transform: rotate(0deg); }
      15% { transform: rotate(16deg); }
      30% { transform: rotate(-16deg); }
      45% { transform: rotate(12deg); }
      60% { transform: rotate(-12deg); }
      75% { transform: rotate(6deg); }
    }
    .icon-ring-anim {
      animation: iconRing 1.8s infinite ease-in-out;
    }

    /* Ẩn thanh cuộn ngang cho danh mục vuốt trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-slate-800">

  <!-- ========================================================================
       1. TOP BAR CHUẨN FLATSOME (Tông nâu Espresso đồng bộ logo GoHome)
       ======================================================================== -->
  <div class="bg-[#1E1612] text-amber-50/90 text-[11px] sm:text-xs border-b border-amber-500/20">
    <div class="flatsome-container py-2 flex flex-wrap items-center justify-between gap-2">
      <div class="flex flex-wrap items-center gap-x-4 gap-y-1">
        <a href="tel:0984932390" class="inline-flex items-center gap-1.5 hover:text-amber-300 transition-colors font-semibold">
          <i class="fa-solid fa-phone text-[#DDA13B] text-[11px]"></i>
          <span>0984 93 23 90</span>
        </a>
        <span class="hidden sm:inline text-amber-200/30">|</span>
        <span class="hidden sm:inline-flex items-center gap-1.5">
          <i class="fa-solid fa-globe text-[#DDA13B] text-[11px]"></i>
          <span>gohome.com</span>
        </span>
        <span class="hidden lg:inline text-amber-200/30">|</span>
        <span class="hidden lg:inline-flex items-center gap-1.5 text-amber-50/80">
          <i class="fa-solid fa-location-dot text-[#DDA13B] text-[11px]"></i>
          <span>VP: 126 Mẹ Thứ, Hòa Xuân, Đà Nẵng</span>
        </span>
      </div>
      <div class="flex items-center gap-3">
        <a href="https://www.facebook.com/xaydunggohome.vn" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition-colors inline-flex items-center gap-1.5">
          <i class="fa-brands fa-facebook text-xs text-[#DDA13B]"></i>
          <span class="hidden sm:inline">Fanpage GoHome</span>
        </a>
        <span class="text-amber-200/30">|</span>
        <a href="https://zalo.me/0984932390" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition-colors font-medium">
          Zalo tư vấn
        </a>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       2. HEADER 2 HÀNG CHUẨN FLATSOME:
          - HÀNG TRÊN: Logo GoHome + Thanh tìm kiếm (có nút tìm kiếm)
          - HÀNG DƯỚI: Thanh danh mục trải đều 1 hàng, tuyệt đối không tràn viền
       ======================================================================== -->
  <header id="site-header" class="sticky top-0 z-40 bg-white shadow-md">
    <!-- HÀNG TRÊN: LOGO & NÚT TÌM KIẾM -->
    <div class="border-b border-[#E8DFD3] bg-white">
      <div class="flatsome-container">
        <div class="flex items-center justify-between gap-2.5 sm:gap-5 py-2.5 lg:py-3">
          <!-- Logo GoHome gọn nhỏ -->
          <a href="#trang-chu" class="flex items-center gap-2 sm:gap-2.5 flex-shrink-0 group" aria-label="Kiến Trúc và Xây Dựng GoHome">
            <img
              id="brand-logo-img"
              src="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w400"
              data-drive-id="1UQTgsjKygWxOx3raSANrATh1I8LQX8wL"
              alt="Logo Kiến Trúc và Xây Dựng GoHome"
              class="h-9 sm:h-11 lg:h-12 w-auto max-w-[130px] object-contain rounded-md shadow-xs"
              onerror="handleDriveImageError(this, 'GoHome')"
            />
            <div class="flex flex-col leading-tight">
              <span class="text-sm sm:text-base lg:text-lg font-extrabold tracking-tight text-[#1E1612] whitespace-nowrap">GOHOME</span>
              <span class="hidden xs:inline sm:inline text-[10px] sm:text-[11px] font-semibold text-[#B86E1D] tracking-wide whitespace-nowrap">Kiến Trúc &amp; Xây Dựng</span>
            </div>
          </a>

          <!-- Ô & Nút Tìm Kiếm ở hàng trên (hiển thị đẹp trên cả điện thoại và máy tính) -->
          <div class="relative flex-1 max-w-xl min-w-0">
            <form id="header-search-form" class="flex items-center w-full rounded-full border border-[#D8CBB8] bg-[#FAF7F2] focus-within:border-[#B86E1D] focus-within:bg-white focus-within:ring-2 focus-within:ring-[#B86E1D]/20 transition-all overflow-hidden">
              <input
                id="header-search-input"
                type="text"
                autocomplete="off"
                placeholder="Tìm nhà phố, biệt thự, dự án Đà Nẵng..."
                class="w-full min-w-0 bg-transparent px-3 sm:px-4 py-1.5 sm:py-2 text-xs sm:text-sm text-[#1E1612] placeholder-stone-400 outline-none"
                aria-label="Tìm kiếm công trình và dịch vụ"
              />
              <button
                type="submit"
                aria-label="Tìm kiếm"
                class="flex-shrink-0 inline-flex items-center justify-center gap-1.5 px-3 sm:px-4 py-2 sm:py-2.5 bg-[#B86E1D] hover:bg-[#935310] text-white text-xs sm:text-sm font-semibold transition-colors"
              >
                <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
                <span class="hidden md:inline whitespace-nowrap">Tìm kiếm</span>
              </button>
            </form>

            <!-- Hộp gợi ý kết quả tìm kiếm trực tiếp -->
            <div id="search-results-box" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white rounded-xl shadow-2xl border border-[#E8DFD3] max-h-80 overflow-y-auto z-50 divide-y divide-stone-100">
            </div>
          </div>

          <!-- Thông tin ngắn gọn trên máy tính lớn (không nút gọi ngay tránh tràn viền) -->
          <div class="hidden xl:flex items-center gap-2.5 flex-shrink-0 text-right">
            <div class="w-9 h-9 rounded-full bg-[#FCF6EC] border border-[#E8DFD3] text-[#B86E1D] flex items-center justify-center">
              <i class="fa-solid fa-award text-sm"></i>
            </div>
            <div class="leading-tight">
              <div class="text-xs font-extrabold text-[#1E1612] whitespace-nowrap">UY TÍN TẠI ĐÀ NẴNG</div>
              <div class="text-[11px] font-medium text-stone-500 whitespace-nowrap">gohome.com</div>
            </div>
          </div>

          <!-- Nút mở Menu Mobile -->
          <button
            type="button"
            onclick="openMobileMenu()"
            class="lg:hidden flex-shrink-0 w-9 h-9 rounded-lg border border-[#E8DFD3] bg-[#FAF7F2] text-[#1E1612] hover:bg-[#FCF6EC] hover:text-[#B86E1D] flex items-center justify-center transition-colors"
            aria-label="Mở menu danh mục"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- HÀNG DƯỚI: THANH DANH MỤC (MÁY TÍNH 1 HÀNG ĐẸP, TỰ CO GIÃN KHÔNG TRÀN VIỀN) -->
    <div class="hidden lg:block bg-[#251B16] border-b-2 border-[#B86E1D]">
      <div class="flatsome-container">
        <nav class="desktop-nav-bar py-0.5" aria-label="Menu danh mục chính">
          <a href="#trang-chu" class="nav-link-item desktop-nav-link font-bold uppercase text-[#DDA13B] hover:text-white transition-colors">
            Trang chủ
          </a>

          <a href="#gioi-thieu" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors">
            Giới thiệu
          </a>

          <!-- Dropdown Công trình thực tế -->
          <div class="flatsome-dropdown-parent flex-shrink-0">
            <a href="#cong-trinh-thuc-te" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors inline-flex items-center gap-1">
              <span>Công trình thực tế</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="flatsome-dropdown-menu absolute left-0 top-full pt-0.5 w-60 z-50">
              <div class="bg-white rounded-b-xl shadow-2xl border border-[#E8DFD3] py-1.5">
                <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('can-ho')" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Khách sạn – Căn hộ – Phòng trọ</a>
                <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('biet-thu')" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Biệt thự</a>
                <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('nha-pho')" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Nhà phố</a>
                <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('van-phong')" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Văn phòng</a>
              </div>
            </div>
          </div>

          <a href="#du-an-da-nang" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors">
            Dự án Đà Nẵng
          </a>

          <!-- Dropdown Lĩnh vực hoạt động -->
          <div class="flatsome-dropdown-parent flex-shrink-0">
            <a href="#linh-vuc" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors inline-flex items-center gap-1">
              <span>Lĩnh vực</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="flatsome-dropdown-menu absolute left-0 top-full pt-0.5 w-60 z-50">
              <div class="bg-white rounded-b-xl shadow-2xl border border-[#E8DFD3] py-1.5">
                <a href="#linh-vuc" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Thiết kế Kiến trúc – Nội thất</a>
                <a href="#linh-vuc" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Thi công phần thô</a>
                <a href="#linh-vuc" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Thi công hoàn thiện</a>
                <a href="#linh-vuc" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Thi công nội thất</a>
              </div>
            </div>
          </div>

          <!-- Dropdown Mẫu thiết kế -->
          <div class="flatsome-dropdown-parent flex-shrink-0">
            <a href="#du-an-da-nang" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors inline-flex items-center gap-1">
              <span>Mẫu thiết kế</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="flatsome-dropdown-menu absolute left-0 top-full pt-0.5 w-52 z-50">
              <div class="bg-white rounded-b-xl shadow-2xl border border-[#E8DFD3] py-1.5">
                <a href="#du-an-da-nang" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Mẫu thiết kế nhà phố</a>
                <a href="#du-an-da-nang" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Mẫu thiết kế biệt thự</a>
                <a href="#du-an-da-nang" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Mẫu thiết kế nội thất</a>
              </div>
            </div>
          </div>

          <!-- Dropdown Báo giá -->
          <div class="flatsome-dropdown-parent flex-shrink-0">
            <a href="#bao-gia" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors inline-flex items-center gap-1">
              <span>Báo giá</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="flatsome-dropdown-menu absolute right-0 top-full pt-0.5 w-56 z-50">
              <div class="bg-white rounded-b-xl shadow-2xl border border-[#E8DFD3] py-1.5">
                <a href="#bao-gia" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Báo giá thiết kế kiến trúc</a>
                <a href="#bao-gia" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Báo giá thi công phần thô</a>
                <a href="#bao-gia" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Báo giá thi công hoàn thiện</a>
                <a href="#bao-gia" class="block px-4 py-2 text-[13px] font-medium text-[#241D18] hover:bg-[#FCF6EC] hover:text-[#B86E1D]">Báo giá thi công trọn gói</a>
              </div>
            </div>
          </div>

          <a href="#tinh-du-toan" class="nav-link-item desktop-nav-link font-bold uppercase text-amber-300 hover:text-white transition-colors">
            Dự toán
          </a>

          <a href="#tin-tuc" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors">
            Tin tức
          </a>

          <a href="#lien-he" class="nav-link-item desktop-nav-link font-semibold uppercase text-amber-50/90 hover:text-[#DDA13B] transition-colors">
            Liên hệ
          </a>
        </nav>
      </div>
    </div>

    <!-- Thanh danh mục phụ trên điện thoại đã được ẩn gọn theo yêu cầu -->
  </header>

  <!-- ========================================================================
       MOBILE OFF-CANVAS MENU (Gọn đẹp, bộ icon đồng bộ chuẩn Flatsome)
       ======================================================================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-slate-900/55 backdrop-blur-[1px] z-50 hidden transition-opacity" onclick="closeMobileMenu()"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[78%] max-w-[285px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col overflow-y-auto">
    <!-- Đầu menu gọn sắc nét -->
    <div class="flex items-center justify-between px-3.5 py-3 border-b border-amber-500/25 bg-[#1E1612] text-white flex-shrink-0">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w200"
          data-drive-id="1UQTgsjKygWxOx3raSANrATh1I8LQX8wL"
          alt="Logo GoHome"
          class="h-7 w-auto object-contain bg-white rounded px-1 py-0.5"
          onerror="handleDriveImageError(this, 'GoHome')"
        />
        <div class="leading-tight">
          <div class="font-extrabold text-xs tracking-wide text-white">GOHOME ĐÀ NẴNG</div>
          <div class="text-[10px] font-medium text-[#DDA13B]">gohome.com</div>
        </div>
      </div>
      <button type="button" onclick="closeMobileMenu()" class="w-8 h-8 rounded-lg flex items-center justify-center text-amber-100/80 hover:text-white hover:bg-white/10 transition-colors" aria-label="Đóng menu">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>

    <!-- Danh sách mục menu gọn gàng kèm icon nổi bật -->
    <nav class="p-2.5 space-y-1 text-[13px] font-semibold text-[#241D18] flex-1">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-house"></i>
        </span>
        <span class="flex-1">Trang chủ</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>

      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-building"></i>
        </span>
        <span class="flex-1">Giới thiệu GoHome</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>

      <!-- Mục Công trình thực tế + 4 danh mục con xếp lưới 2x2 siêu gọn -->
      <div class="rounded-xl bg-[#FAF7F2] border border-[#E8DFD3]/80 p-1.5 my-1">
        <a href="#cong-trinh-thuc-te" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-1.5 py-1.5 rounded-lg text-[#B86E1D] font-bold">
          <span class="w-7 h-7 rounded-lg bg-[#B86E1D] text-white flex items-center justify-center text-xs flex-shrink-0 shadow-xs">
            <i class="fa-solid fa-helmet-safety"></i>
          </span>
          <span class="flex-1">Công trình thực tế</span>
        </a>
        <div class="grid grid-cols-2 gap-1.5 pt-1.5 px-1 text-[11px] font-medium text-stone-600">
          <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('nha-pho'); closeMobileMenu();" class="flex items-center gap-1.5 px-2 py-1.5 rounded-md bg-white border border-[#E8DFD3] hover:border-[#B86E1D] hover:text-[#B86E1D] transition-colors">
            <i class="fa-solid fa-house-chimney text-[10px] text-[#B86E1D]"></i>
            <span class="truncate">Nhà phố</span>
          </a>
          <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('biet-thu'); closeMobileMenu();" class="flex items-center gap-1.5 px-2 py-1.5 rounded-md bg-white border border-[#E8DFD3] hover:border-[#B86E1D] hover:text-[#B86E1D] transition-colors">
            <i class="fa-solid fa-landmark text-[10px] text-[#B86E1D]"></i>
            <span class="truncate">Biệt thự</span>
          </a>
          <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('can-ho'); closeMobileMenu();" class="flex items-center gap-1.5 px-2 py-1.5 rounded-md bg-white border border-[#E8DFD3] hover:border-[#B86E1D] hover:text-[#B86E1D] transition-colors">
            <i class="fa-solid fa-hotel text-[10px] text-[#B86E1D]"></i>
            <span class="truncate">KS – Căn hộ</span>
          </a>
          <a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('van-phong'); closeMobileMenu();" class="flex items-center gap-1.5 px-2 py-1.5 rounded-md bg-white border border-[#E8DFD3] hover:border-[#B86E1D] hover:text-[#B86E1D] transition-colors">
            <i class="fa-solid fa-briefcase text-[10px] text-[#B86E1D]"></i>
            <span class="truncate">Văn phòng</span>
          </a>
        </div>
      </div>

      <a href="#du-an-da-nang" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-city"></i>
        </span>
        <span class="flex-1">Dự án tại Đà Nẵng</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>

      <a href="#linh-vuc" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-compass-drafting"></i>
        </span>
        <span class="flex-1">Lĩnh vực hoạt động</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>

      <a href="#bao-gia" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-file-invoice-dollar"></i>
        </span>
        <span class="flex-1">Báo giá thiết kế &amp; thi công</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>

      <a href="#tinh-du-toan" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg bg-[#FCF6EC] border border-[#DDA13B]/45 text-[#935310] font-bold hover:bg-[#B86E1D] hover:text-white transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#B86E1D] text-white flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-calculator"></i>
        </span>
        <span class="flex-1">Tính dự toán xây dựng</span>
        <i class="fa-solid fa-chevron-right text-[9px] opacity-70"></i>
      </a>

      <a href="#doi-tac" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-handshake"></i>
        </span>
        <span class="flex-1">Đối tác tiêu biểu</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>

      <a href="#tin-tuc" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-newspaper"></i>
        </span>
        <span class="flex-1">Tin tức &amp; Kiến thức</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>

      <a href="#lien-he" onclick="closeMobileMenu()" class="flex items-center gap-2.5 px-2.5 py-2 rounded-lg hover:bg-[#FCF6EC] hover:text-[#B86E1D] transition-colors">
        <span class="w-7 h-7 rounded-lg bg-[#FCF6EC] text-[#B86E1D] flex items-center justify-center text-xs flex-shrink-0">
          <i class="fa-solid fa-map-location-dot"></i>
        </span>
        <span class="flex-1">Liên hệ &amp; Bản đồ</span>
        <i class="fa-solid fa-chevron-right text-[9px] text-stone-300"></i>
      </a>
    </nav>

    <!-- Chân menu gọn gàng với thông tin liên hệ nhanh -->
    <div class="p-3 border-t border-[#E8DFD3] bg-[#FAF7F2] text-[11px] text-stone-600 space-y-1.5 flex-shrink-0">
      <a href="tel:0984932390" class="flex items-center gap-2 font-bold text-[#1E1612] hover:text-[#B86E1D]">
        <i class="fa-solid fa-phone-volume text-[#B86E1D] w-4 text-center"></i>
        <span>Hotline: 0984 93 23 90</span>
      </a>
      <p class="flex items-start gap-2 leading-snug">
        <i class="fa-solid fa-building text-[#B86E1D] w-4 text-center mt-0.5"></i>
        <span>VP: 126 Mẹ Thứ, Hòa Xuân, Đà Nẵng</span>
      </p>
      <p class="flex items-start gap-2 leading-snug">
        <i class="fa-solid fa-location-dot text-[#B86E1D] w-4 text-center mt-0.5"></i>
        <span>Trụ sở: 09 Tùng Lâm 8, Cẩm Lệ, Đà Nẵng</span>
      </p>
    </div>
  </aside>

  <!-- ========================================================================
       3. HERO SLIDER: 2 ẢNH BANNER MỚI TỰ TRƯỢT 3 GIÂY - FULL TRÀN ĐẸP PC & MOBILE
          - Hiển thị full 100% bề ngang, không khoảng trắng hai bên
          - Kích thước 2 banner bằng nhau tuyệt đối, dấu chấm nằm ngoài tránh che chữ
       ======================================================================== -->
  <section id="trang-chu" class="pt-0 pb-3 sm:pt-3 sm:pb-5 bg-white">
    <div class="w-full sm:w-[98%] sm:max-w-[98%] mx-auto sm:px-3">
      <div id="hero-slider" class="hero-slider-wrapper">
        <div class="hero-slides-grid">

          <!-- BANNER 1 -->
          <div class="hero-slide active" data-slide="0">
            <img
              src="https://lh3.googleusercontent.com/d/1EupTlLum0HW_8_R4it3sDIzbWaXF6sJw=w1800"
              data-drive-id="1EupTlLum0HW_8_R4it3sDIzbWaXF6sJw"
              alt="Banner 1 - Kiến Trúc và Xây Dựng GoHome Đà Nẵng"
              class="hero-slide-img"
              onerror="handleDriveImageError(this, 'GoHome+Banner+1')"
            />
          </div>

          <!-- BANNER 2 -->
          <div class="hero-slide" data-slide="1">
            <img
              src="https://lh3.googleusercontent.com/d/1w2TWWn8u-QUljlX4Bc4veM35z-LcJ116=w1800"
              data-drive-id="1w2TWWn8u-QUljlX4Bc4veM35z-LcJ116"
              alt="Banner 2 - Kiến Trúc và Xây Dựng GoHome Đà Nẵng"
              class="hero-slide-img"
              onerror="handleDriveImageError(this, 'GoHome+Banner+2')"
            />
          </div>

        </div>

        <!-- Nút chuyển Banner Trái / Phải gọn gàng -->
        <button
          type="button"
          id="hero-prev"
          aria-label="Banner trước"
          class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-[#1E1612]/60 hover:bg-[#B86E1D] text-white flex items-center justify-center transition-colors backdrop-blur-sm border border-white/25 shadow-md"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          type="button"
          id="hero-next"
          aria-label="Banner tiếp theo"
          class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-[#1E1612]/60 hover:bg-[#B86E1D] text-white flex items-center justify-center transition-colors backdrop-blur-sm border border-white/25 shadow-md"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>
      </div>

      <!-- Chấm chỉ báo 2 Slide nằm gọn bên dưới ảnh để không che chữ dưới banner -->
      <div class="flex items-center justify-center gap-2 pt-2.5">
        <button type="button" class="hero-dot w-7 h-2 rounded-full bg-[#B86E1D] transition-all" data-index="0" aria-label="Xem banner 1"></button>
        <button type="button" class="hero-dot w-2.5 h-2 rounded-full bg-stone-300 hover:bg-[#B86E1D] transition-all" data-index="1" aria-label="Xem banner 2"></button>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       4. DỊCH VỤ TIÊU BIỂU (Bố cục UX Builder 4 cột chuẩn tintruongthinh.com)
       ======================================================================== -->
  <section id="linh-vuc" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-100">
    <div class="flatsome-container">
      <div class="text-center mb-6 sm:mb-8">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Dịch Vụ Tiêu Biểu</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          Giải pháp toàn diện từ ý tưởng thiết kế kiến trúc, kết cấu, thi công phần thô đến hoàn thiện nội thất trọn gói.
        </p>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
        <!-- Dịch vụ 1 -->
        <a href="#form-bao-gia" class="group bg-white rounded-xl p-4 sm:p-6 border border-slate-200/80 hover:border-[#C85A17] hover:shadow-md transition-all flex flex-col items-center text-center">
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-xl bg-[#FFF6F0] text-[#C85A17] group-hover:bg-[#C85A17] group-hover:text-white flex items-center justify-center text-xl sm:text-2xl mb-3 transition-colors">
            <i class="fa-solid fa-compass-drafting"></i>
          </div>
          <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] group-hover:text-[#C85A17] mb-1.5 leading-snug">
            Thiết Kế Kiến Trúc – Nội Thất
          </h3>
          <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
            Hồ sơ kiến trúc 3D, kết cấu, điện nước và phối cảnh nội thất tối ưu công năng, phong thủy.
          </p>
        </a>

        <!-- Dịch vụ 2 -->
        <a href="#form-bao-gia" class="group bg-white rounded-xl p-4 sm:p-6 border border-slate-200/80 hover:border-[#C85A17] hover:shadow-md transition-all flex flex-col items-center text-center">
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-xl bg-[#FFF6F0] text-[#C85A17] group-hover:bg-[#C85A17] group-hover:text-white flex items-center justify-center text-xl sm:text-2xl mb-3 transition-colors">
            <i class="fa-solid fa-trowel-bricks"></i>
          </div>
          <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] group-hover:text-[#C85A17] mb-1.5 leading-snug">
            Thi Công Phần Thô
          </h3>
          <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
            Kết cấu móng, cột, dầm, sàn chuẩn kỹ thuật, sử dụng vật tư chính hãng Hòa Phát, Sông Gianh.
          </p>
        </a>

        <!-- Dịch vụ 3 -->
        <a href="#form-bao-gia" class="group bg-white rounded-xl p-4 sm:p-6 border border-slate-200/80 hover:border-[#C85A17] hover:shadow-md transition-all flex flex-col items-center text-center">
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-xl bg-[#FFF6F0] text-[#C85A17] group-hover:bg-[#C85A17] group-hover:text-white flex items-center justify-center text-xl sm:text-2xl mb-3 transition-colors">
            <i class="fa-solid fa-helmet-safety"></i>
          </div>
          <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] group-hover:text-[#C85A17] mb-1.5 leading-snug">
            Thi Công Hoàn Thiện Trọn Gói
          </h3>
          <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
            Xây nhà chìa khóa trao tay không phát sinh chi phí, giám sát tiến độ minh bạch từng hạng mục.
          </p>
        </a>

        <!-- Dịch vụ 4 -->
        <a href="#form-bao-gia" class="group bg-white rounded-xl p-4 sm:p-6 border border-slate-200/80 hover:border-[#C85A17] hover:shadow-md transition-all flex flex-col items-center text-center">
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-xl bg-[#FFF6F0] text-[#C85A17] group-hover:bg-[#C85A17] group-hover:text-white flex items-center justify-center text-xl sm:text-2xl mb-3 transition-colors">
            <i class="fa-solid fa-couch"></i>
          </div>
          <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] group-hover:text-[#C85A17] mb-1.5 leading-snug">
            Thi Công Nội Thất
          </h3>
          <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
            Sản xuất và lắp đặt nội thất gỗ cao cấp sắc nét theo bản vẽ 3D cho nhà phố, biệt thự, căn hộ.
          </p>
        </a>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       5. GIỚI THIỆU GOHOME & THẾ MẠNH CỦA CHÚNG TÔI (Giống cấu trúc tintruongthinh.com)
       ======================================================================== -->
  <section id="gioi-thieu" class="py-10 sm:py-14 bg-white">
    <div class="flatsome-container">
      <!-- Hàng giới thiệu 2 cột Flatsome -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center mb-10 sm:mb-12">
        <div class="lg:col-span-6 space-y-4">
          <div class="inline-block text-xs font-bold uppercase tracking-wider text-[#C85A17]">
            Về chúng tôi • MST: 0402125055
          </div>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-[#1A2B3C] leading-snug">
            CÔNG TY TNHH MTV KIẾN TRÚC VÀ XÂY DỰNG GOHOME
          </h2>
          <p class="text-sm text-slate-600 leading-relaxed">
            <strong>Kiến Trúc và Xây Dựng GoHome</strong> (Website chính thức: <strong>gohome.com</strong>) là đơn vị uy tín chuyên Thiết kế – Thi công xây dựng và Nội thất các công trình <strong>Nhà phố, Biệt thự, Căn hộ cho thuê, Khách sạn, Văn phòng</strong> tại Đà Nẵng và khu vực miền Trung.
          </p>
          <p class="text-sm text-slate-600 leading-relaxed">
            Với phương châm đặt cái <strong>"TÂM"</strong> trong từng nét vẽ và viên gạch, GoHome luôn cam kết tiêu chuẩn <strong>An toàn – Chất lượng – Đúng tiến độ – Minh bạch chi phí</strong>, giúp mỗi gia chủ an tâm tuyệt đối khi xây dựng tổ ấm mơ ước.
          </p>

          <!-- Chỉ số nổi bật -->
          <div class="grid grid-cols-3 gap-3 pt-2">
            <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3 text-center">
              <div class="text-lg sm:text-2xl font-extrabold text-[#C85A17]">100+</div>
              <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Công trình bàn giao</div>
            </div>
            <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3 text-center">
              <div class="text-lg sm:text-2xl font-extrabold text-[#C85A17]">100%</div>
              <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Vật tư chuẩn cam kết</div>
            </div>
            <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3 text-center">
              <div class="text-lg sm:text-2xl font-extrabold text-[#C85A17]">5 Năm</div>
              <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Bảo hành kết cấu</div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-6">
          <div class="rounded-xl overflow-hidden shadow-md border border-slate-200 aspect-[16/10] bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1c15Y5HaBAjtGnLXO5bDoo9HNrBCmymrd=w1200"
              data-drive-id="1c15Y5HaBAjtGnLXO5bDoo9HNrBCmymrd"
              alt="Giới thiệu Công ty TNHH MTV Kiến Trúc và Xây Dựng GoHome Đà Nẵng"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, 'GoHome+Da+Nang')"
            />
          </div>
        </div>
      </div>

      <!-- 6 Thế mạnh của GoHome -->
      <div class="text-center mb-6">
        <div class="section-title-bar">
          <h3 class="text-base sm:text-xl font-extrabold uppercase text-[#1A2B3C]">Thế Mạnh Của GoHome</h3>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200/70 flex items-start gap-3.5">
          <div class="w-10 h-10 rounded-lg bg-[#C85A17] text-white flex items-center justify-center flex-shrink-0 text-base">
            <i class="fa-solid fa-users-gear"></i>
          </div>
          <div>
            <h4 class="text-sm font-bold text-[#1A2B3C] mb-1">Kiến trúc sư &amp; kỹ sư chuyên nghiệp</h4>
            <p class="text-xs text-slate-600 leading-relaxed">Đội ngũ thiết kế sáng tạo kết hợp cùng kỹ sư hiện trường giàu kinh nghiệm và thợ tay nghề cao.</p>
          </div>
        </div>

        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200/70 flex items-start gap-3.5">
          <div class="w-10 h-10 rounded-lg bg-[#C85A17] text-white flex items-center justify-center flex-shrink-0 text-base">
            <i class="fa-solid fa-layer-group"></i>
          </div>
          <div>
            <h4 class="text-sm font-bold text-[#1A2B3C] mb-1">Cập nhật xu hướng kiến trúc hiện đại</h4>
            <p class="text-xs text-slate-600 leading-relaxed">Ứng dụng giải pháp lấy sáng, thông gió tự nhiên và vật liệu bền đẹp phù hợp khí hậu Đà Nẵng.</p>
          </div>
        </div>

        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200/70 flex items-start gap-3.5">
          <div class="w-10 h-10 rounded-lg bg-[#C85A17] text-white flex items-center justify-center flex-shrink-0 text-base">
            <i class="fa-solid fa-clipboard-check"></i>
          </div>
          <div>
            <h4 class="text-sm font-bold text-[#1A2B3C] mb-1">Giám sát tiến độ chuẩn xác</h4>
            <p class="text-xs text-slate-600 leading-relaxed">Báo cáo hình ảnh thi công thực tế định kỳ giúp chủ đầu tư dễ dàng theo dõi công trình mọi lúc mọi nơi.</p>
          </div>
        </div>

        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200/70 flex items-start gap-3.5">
          <div class="w-10 h-10 rounded-lg bg-[#C85A17] text-white flex items-center justify-center flex-shrink-0 text-base">
            <i class="fa-solid fa-shield-halved"></i>
          </div>
          <div>
            <h4 class="text-sm font-bold text-[#1A2B3C] mb-1">Bảo hành công trình lâu dài</h4>
            <p class="text-xs text-slate-600 leading-relaxed">Chế độ bảo hành kết cấu lên đến 5 năm, hỗ trợ bảo trì nhanh chóng để gia chủ an tâm sử dụng.</p>
          </div>
        </div>

        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200/70 flex items-start gap-3.5">
          <div class="w-10 h-10 rounded-lg bg-[#C85A17] text-white flex items-center justify-center flex-shrink-0 text-base">
            <i class="fa-solid fa-file-invoice-dollar"></i>
          </div>
          <div>
            <h4 class="text-sm font-bold text-[#1A2B3C] mb-1">Chi phí minh bạch, hợp lý</h4>
            <p class="text-xs text-slate-600 leading-relaxed">Dự toán bóc tách khối lượng rõ ràng ngay từ đầu, tối ưu ngân sách và cam kết không phát sinh vô lý.</p>
          </div>
        </div>

        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200/70 flex items-start gap-3.5">
          <div class="w-10 h-10 rounded-lg bg-[#C85A17] text-white flex items-center justify-center flex-shrink-0 text-base">
            <i class="fa-solid fa-headset"></i>
          </div>
          <div>
            <h4 class="text-sm font-bold text-[#1A2B3C] mb-1">Hỗ trợ tư vấn miễn phí 24/7</h4>
            <p class="text-xs text-slate-600 leading-relaxed">Tư vấn pháp lý xây dựng, phương án mặt bằng sơ bộ và khái toán chi phí hoàn toàn miễn phí.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       6. CÔNG TRÌNH THỰC TẾ THI CÔNG XÂY DỰNG (9 ảnh thực tế từ Google Drive)
          - Danh mục chữ nhỏ gọn, không xuống dòng tên danh mục
          - 2 cột trên điện thoại, 3-4 cột trên máy tính
          - Tên sản phẩm/công trình hiển thị đầy đủ, không tràn hay thiếu chữ
          - KHÔNG để các nhãn dán/badge đè lên hình ảnh
       ======================================================================== -->
  <section id="cong-trinh-thuc-te" class="py-10 sm:py-14 bg-slate-50 border-t border-slate-100">
    <div class="flatsome-container">
      <div class="text-center mb-5 sm:mb-7">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Công Trình Thực Tế Thi Công</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          Hình ảnh thực tế tại công trường và công trình đã hoàn thiện do đội ngũ GoHome trực tiếp triển khai.
        </p>
      </div>

      <!-- Thanh lọc danh mục tối ưu gọn đẹp trên máy tính & điện thoại (không xuống dòng tên danh mục) -->
      <div class="flex flex-wrap items-center justify-center gap-2 mb-6 sm:mb-8">
        <button type="button" onclick="selectConstructionCategory('all')" data-cat="all" class="cat-filter-btn active px-3 sm:px-4 py-1.5 sm:py-2 rounded-lg border border-slate-300 bg-white text-slate-700 text-[11px] sm:text-xs font-semibold">
          Tất cả
        </button>
        <button type="button" onclick="selectConstructionCategory('nha-pho')" data-cat="nha-pho" class="cat-filter-btn px-3 sm:px-4 py-1.5 sm:py-2 rounded-lg border border-slate-300 bg-white text-slate-700 text-[11px] sm:text-xs font-semibold hover:border-[#C85A17] hover:text-[#C85A17]">
          Nhà phố
        </button>
        <button type="button" onclick="selectConstructionCategory('biet-thu')" data-cat="biet-thu" class="cat-filter-btn px-3 sm:px-4 py-1.5 sm:py-2 rounded-lg border border-slate-300 bg-white text-slate-700 text-[11px] sm:text-xs font-semibold hover:border-[#C85A17] hover:text-[#C85A17]">
          Biệt thự
        </button>
        <button type="button" onclick="selectConstructionCategory('can-ho')" data-cat="can-ho" class="cat-filter-btn px-3 sm:px-4 py-1.5 sm:py-2 rounded-lg border border-slate-300 bg-white text-slate-700 text-[11px] sm:text-xs font-semibold hover:border-[#C85A17] hover:text-[#C85A17]">
          Khách sạn – Căn hộ
        </button>
        <button type="button" onclick="selectConstructionCategory('van-phong')" data-cat="van-phong" class="cat-filter-btn px-3 sm:px-4 py-1.5 sm:py-2 rounded-lg border border-slate-300 bg-white text-slate-700 text-[11px] sm:text-xs font-semibold hover:border-[#C85A17] hover:text-[#C85A17]">
          Văn phòng
        </button>
      </div>

      <!-- Lưới sản phẩm/công trình: 2 cột trên điện thoại, 3 cột trên tablet, 4 cột trên desktop -->
      <div id="construction-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
        <!-- Dữ liệu được render tự động từ mảng thực tế 9 ảnh Google Drive -->
      </div>
    </div>
  </section>

  <!-- ========================================================================
       7. DANH MỤC CÁC DỰ ÁN TẠI ĐÀ NẴNG (10 ảnh dự án Đà Nẵng từ Google Drive)
          - Chia 2 cột trên điện thoại, 4-5 cột trên máy tính
          - Tên công trình rõ ràng, không tràn viền hay thiếu chữ, KHÔNG nhãn dán
       ======================================================================== -->
  <section id="du-an-da-nang" class="py-10 sm:py-14 bg-white border-t border-slate-100">
    <div class="flatsome-container">
      <div class="text-center mb-6 sm:mb-8">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Các Dự Án Tại Đà Nẵng</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          Tuyển tập các công trình thiết kế và thi công tiêu biểu của GoHome tại Hòa Xuân, Cẩm Lệ, Hải Châu, Sơn Trà, Ngũ Hành Sơn và Liên Chiểu.
        </p>
      </div>

      <div id="danang-projects-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4">
        <!-- Dữ liệu được render tự động từ 10 ảnh dự án Đà Nẵng Google Drive -->
      </div>
    </div>
  </section>

  <!-- ========================================================================
       8. BẢNG BÁO GIÁ THAM KHẢO (Danh mục Báo giá từ web mẫu tintruongthinh.com)
       ======================================================================== -->
  <section id="bao-gia" class="py-10 sm:py-14 bg-slate-50 border-t border-slate-100">
    <div class="flatsome-container">
      <div class="text-center mb-6 sm:mb-8">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Báo Giá Thiết Kế &amp; Thi Công</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          Đơn giá minh bạch theo từng hạng mục, hỗ trợ khảo sát thực tế và lập dự toán chi tiết hoàn toàn miễn phí.
        </p>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
        <div class="bg-white rounded-xl p-4 sm:p-6 border border-slate-200 flex flex-col justify-between hover:border-[#C85A17] hover:shadow-md transition-all">
          <div>
            <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] leading-snug mb-2">Báo Giá Thiết Kế Kiến Trúc</h3>
            <div class="text-base sm:text-xl font-extrabold text-[#C85A17] mb-3">Từ 150.000đ <span class="text-[11px] font-medium text-slate-500">/m²</span></div>
            <ul class="space-y-1.5 text-[11px] sm:text-xs text-slate-600 mb-4">
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Phối cảnh 3D mặt tiền</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Hồ sơ kiến trúc, kết cấu</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Bản vẽ điện nước chi tiết</li>
            </ul>
          </div>
          <a href="#form-bao-gia" onclick="prefillQuoteType('Thiết kế kiến trúc')" class="w-full text-center py-2 px-3 rounded-lg bg-[#1A2B3C] hover:bg-[#C85A17] text-white text-xs font-semibold transition-colors">
            Nhận báo giá
          </a>
        </div>

        <div class="bg-white rounded-xl p-4 sm:p-6 border border-slate-200 flex flex-col justify-between hover:border-[#C85A17] hover:shadow-md transition-all">
          <div>
            <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] leading-snug mb-2">Báo Giá Thi Công Phần Thô</h3>
            <div class="text-base sm:text-xl font-extrabold text-[#C85A17] mb-3">Từ 3.600.000đ <span class="text-[11px] font-medium text-slate-500">/m²</span></div>
            <ul class="space-y-1.5 text-[11px] sm:text-xs text-slate-600 mb-4">
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Vật tư phần thô chính hãng</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Nhân công hoàn thiện chuẩn</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Giám sát kỹ sư trực tiếp</li>
            </ul>
          </div>
          <a href="#form-bao-gia" onclick="prefillQuoteType('Thi công phần thô')" class="w-full text-center py-2 px-3 rounded-lg bg-[#1A2B3C] hover:bg-[#C85A17] text-white text-xs font-semibold transition-colors">
            Nhận báo giá
          </a>
        </div>

        <div class="bg-white rounded-xl p-4 sm:p-6 border border-slate-200 flex flex-col justify-between hover:border-[#C85A17] hover:shadow-md transition-all">
          <div>
            <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] leading-snug mb-2">Báo Giá Thi Công Hoàn Thiện</h3>
            <div class="text-base sm:text-xl font-extrabold text-[#C85A17] mb-3">Từ 2.400.000đ <span class="text-[11px] font-medium text-slate-500">/m²</span></div>
            <ul class="space-y-1.5 text-[11px] sm:text-xs text-slate-600 mb-4">
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Ốp lát gạch, đá, sơn nước</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Trần thạch cao, hệ cửa nhôm</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Lắp đặt thiết bị vệ sinh, điện</li>
            </ul>
          </div>
          <a href="#form-bao-gia" onclick="prefillQuoteType('Thi công hoàn thiện')" class="w-full text-center py-2 px-3 rounded-lg bg-[#1A2B3C] hover:bg-[#C85A17] text-white text-xs font-semibold transition-colors">
            Nhận báo giá
          </a>
        </div>

        <div class="bg-white rounded-xl p-4 sm:p-6 border-2 border-[#C85A17] flex flex-col justify-between shadow-sm hover:shadow-md transition-all">
          <div>
            <h3 class="text-xs sm:text-base font-bold text-[#1A2B3C] leading-snug mb-2">Báo Giá Xây Nhà Trọn Gói</h3>
            <div class="text-base sm:text-xl font-extrabold text-[#C85A17] mb-3">Từ 5.800.000đ <span class="text-[11px] font-medium text-slate-500">/m²</span></div>
            <ul class="space-y-1.5 text-[11px] sm:text-xs text-slate-600 mb-4">
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Miễn phí xin phép xây dựng</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Tặng gói thiết kế kiến trúc</li>
              <li><i class="fa-solid fa-check text-[#C85A17] mr-1.5"></i>Chìa khóa trao tay, không phát sinh</li>
            </ul>
          </div>
          <a href="#form-bao-gia" onclick="prefillQuoteType('Xây nhà trọn gói')" class="w-full text-center py-2 px-3 rounded-lg bg-[#C85A17] hover:bg-[#A0440C] text-white text-xs font-semibold transition-colors">
            Nhận báo giá
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       8B. CÔNG CỤ TÍNH DỰ TOÁN CHI PHÍ XÂY DỰNG ONLINE (Chuẩn kỹ thuật Đà Nẵng)
       ======================================================================== -->
  <section id="tinh-du-toan" class="py-10 sm:py-14 bg-white border-t border-slate-200/80">
    <div class="flatsome-container">
      <div class="text-center mb-6 sm:mb-8">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Tính Dự Toán Chi Phí Xây Dựng</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          Nhập kích thước khu đất, số tầng và gói thi công để ước tính nhanh tổng diện tích xây dựng và chi phí đầu tư dự kiến tại Đà Nẵng.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 lg:gap-7 items-stretch">
        <!-- Cột trái: Nhập thông số công trình -->
        <div class="lg:col-span-7 bg-[#FAF7F2] rounded-2xl border border-[#E8DFD3] p-4 sm:p-6 shadow-xs space-y-4">
          <div class="flex items-center gap-2.5 pb-3 border-b border-[#E8DFD3]">
            <span class="w-9 h-9 rounded-lg bg-[#B86E1D] text-white flex items-center justify-center text-sm shadow-xs">
              <i class="fa-solid fa-calculator"></i>
            </span>
            <div>
              <h3 class="text-sm sm:text-base font-bold text-[#1E1612]">Thông Số Công Trình Dự Kiến</h3>
              <p class="text-[11px] text-stone-500">Hệ số diện tích được tính theo tiêu chuẩn xây dựng dân dụng phổ biến</p>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <div>
              <label for="est-type" class="block text-xs font-semibold text-[#1E1612] mb-1">Loại công trình</label>
              <select id="est-type" onchange="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] focus:ring-2 focus:ring-[#B86E1D]/20 outline-none">
                <option value="Nhà phố hiện đại">Nhà phố hiện đại</option>
                <option value="Biệt thự phố / sân vườn">Biệt thự phố / sân vườn</option>
                <option value="Căn hộ dịch vụ – Khách sạn">Căn hộ dịch vụ – Khách sạn</option>
                <option value="Văn phòng kết hợp nhà ở">Văn phòng kết hợp nhà ở</option>
              </select>
            </div>

            <div>
              <label for="est-package" class="block text-xs font-semibold text-[#1E1612] mb-1">Gói dịch vụ thi công</label>
              <select id="est-package" onchange="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] focus:ring-2 focus:ring-[#B86E1D]/20 outline-none">
                <option value="3600000" data-name="Thi công phần thô">Phần thô &amp; nhân công hoàn thiện (3,6 tr/m²)</option>
                <option value="5800000" data-name="Xây nhà trọn gói (Tiêu chuẩn)" selected>Xây nhà trọn gói – Tiêu chuẩn (5,8 tr/m²)</option>
                <option value="6500000" data-name="Xây nhà trọn gói (Khá)">Xây nhà trọn gói – Vật tư khá (6,5 tr/m²)</option>
                <option value="7500000" data-name="Xây nhà trọn gói (Cao cấp)">Xây nhà trọn gói – Cao cấp (7,5 tr/m²)</option>
              </select>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-2.5 sm:gap-3.5">
            <div>
              <label for="est-width" class="block text-[11px] sm:text-xs font-semibold text-[#1E1612] mb-1">Chiều rộng (m)</label>
              <input id="est-width" type="number" min="2" max="50" step="0.5" value="5" oninput="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm font-semibold rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] focus:ring-2 focus:ring-[#B86E1D]/20 outline-none" />
            </div>
            <div>
              <label for="est-length" class="block text-[11px] sm:text-xs font-semibold text-[#1E1612] mb-1">Chiều dài (m)</label>
              <input id="est-length" type="number" min="4" max="100" step="0.5" value="20" oninput="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm font-semibold rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] focus:ring-2 focus:ring-[#B86E1D]/20 outline-none" />
            </div>
            <div>
              <label for="est-floors" class="block text-[11px] sm:text-xs font-semibold text-[#1E1612] mb-1">Số tầng</label>
              <input id="est-floors" type="number" min="1" max="10" step="1" value="3" oninput="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm font-semibold rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] focus:ring-2 focus:ring-[#B86E1D]/20 outline-none" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div>
              <label for="est-foundation" class="block text-xs font-semibold text-[#1E1612] mb-1">Loại móng</label>
              <select id="est-foundation" onchange="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] outline-none">
                <option value="0.3">Móng đơn (30%)</option>
                <option value="0.5" selected>Móng băng (50%)</option>
                <option value="0.4">Móng cọc (40%)</option>
              </select>
            </div>

            <div>
              <label for="est-roof" class="block text-xs font-semibold text-[#1E1612] mb-1">Loại mái</label>
              <select id="est-roof" onchange="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] outline-none">
                <option value="0.3">Mái tôn (30%)</option>
                <option value="0.5" selected>Mái BTCT bằng (50%)</option>
                <option value="0.7">Mái Thái / Mái Nhật (70%)</option>
              </select>
            </div>

            <div>
              <label for="est-tum" class="block text-xs font-semibold text-[#1E1612] mb-1">Tầng tum / Sân thượng</label>
              <select id="est-tum" onchange="calculateEstimate()" class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-[#D8CBB8] bg-white focus:border-[#B86E1D] outline-none">
                <option value="0" selected>Không có tầng tum</option>
                <option value="0.3">Sân thượng / Tum nhỏ (30%)</option>
                <option value="0.5">Tầng tum + sân thượng (50%)</option>
              </select>
            </div>
          </div>

          <button type="button" onclick="calculateEstimate()" class="w-full py-2.5 px-5 rounded-lg bg-[#1E1612] hover:bg-[#B86E1D] text-white font-bold text-xs sm:text-sm uppercase tracking-wide transition-colors flex items-center justify-center gap-2">
            <i class="fa-solid fa-arrows-rotate"></i>
            <span>Tính Dự Toán Ngay</span>
          </button>
        </div>

        <!-- Cột phải: Bảng kết quả dự toán chi tiết -->
        <div class="lg:col-span-5 bg-[#1E1612] text-white rounded-2xl p-5 sm:p-6 shadow-xl border border-[#DDA13B]/35 flex flex-col justify-between">
          <div class="space-y-4">
            <div class="flex items-center justify-between border-b border-white/15 pb-3">
              <div>
                <div class="text-[11px] font-bold uppercase tracking-wider text-[#DDA13B]">Kết quả khái toán</div>
                <h3 class="text-base sm:text-lg font-extrabold text-white">Bảng Chi Tiết Dự Toán</h3>
              </div>
              <span class="w-10 h-10 rounded-xl bg-[#B86E1D]/25 border border-[#DDA13B]/40 text-[#DDA13B] flex items-center justify-center text-lg">
                <i class="fa-solid fa-file-invoice-dollar"></i>
              </span>
            </div>

            <!-- Danh sách bóc tách diện tích -->
            <div class="space-y-2.5 text-xs sm:text-sm">
              <div class="flex items-center justify-between py-1.5 border-b border-white/10">
                <span class="text-amber-50/75">Diện tích 1 sàn (<span id="res-dim">5m × 20m</span>):</span>
                <strong id="res-base-area" class="text-white">100 m²</strong>
              </div>
              <div class="flex items-center justify-between py-1.5 border-b border-white/10">
                <span class="text-amber-50/75">Diện tích móng quy đổi:</span>
                <strong id="res-foundation-area" class="text-white">50 m²</strong>
              </div>
              <div class="flex items-center justify-between py-1.5 border-b border-white/10">
                <span class="text-amber-50/75">Diện tích các tầng (<span id="res-floors-lbl">3 tầng</span>):</span>
                <strong id="res-floors-area" class="text-white">300 m²</strong>
              </div>
              <div class="flex items-center justify-between py-1.5 border-b border-white/10">
                <span class="text-amber-50/75">Diện tích mái &amp; tum quy đổi:</span>
                <strong id="res-roof-area" class="text-white">50 m²</strong>
              </div>
              <div class="flex items-center justify-between py-1.5 border-b border-white/15">
                <span class="text-amber-100 font-semibold">Tổng diện tích xây dựng:</span>
                <strong id="res-total-area" class="text-[#DDA13B] text-sm sm:text-base">400 m²</strong>
              </div>
              <div class="flex items-center justify-between py-1">
                <span class="text-amber-50/75">Đơn giá áp dụng:</span>
                <strong id="res-unit-price" class="text-white">5.800.000 đ/m²</strong>
              </div>
            </div>

            <!-- Tổng chi phí nổi bật -->
            <div class="rounded-xl bg-gradient-to-r from-[#B86E1D]/30 to-[#DDA13B]/20 border border-[#DDA13B]/50 p-4 text-center">
              <div class="text-[11px] uppercase tracking-wider text-amber-200 font-semibold mb-1">Tổng Chi Phí Dự Toán Tham Khảo</div>
              <div id="res-total-cost" class="text-2xl sm:text-3xl font-extrabold text-[#FCD385] tracking-tight">2.320.000.000 VNĐ</div>
            </div>
          </div>

          <div class="pt-4 space-y-2.5">
            <button type="button" onclick="sendEstimateToForm()" class="w-full py-3 px-4 rounded-xl bg-[#B86E1D] hover:bg-[#935310] text-white font-bold text-xs sm:text-sm uppercase tracking-wide shadow-lg transition-all flex items-center justify-center gap-2">
              <i class="fa-solid fa-paper-plane"></i>
              <span>Gửi dự toán nhận báo giá chi tiết</span>
            </button>
            <p class="text-[11px] text-amber-100/65 text-center leading-relaxed">
              * Mức giá trên mang tính chất khái toán tham khảo. Liên hệ Hotline <strong>0984 93 23 90</strong> để khảo sát và lập bảng dự toán chính xác theo bản vẽ.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       9. FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ (Chuẩn tintruongthinh.com)
       ======================================================================== -->
  <section id="form-bao-gia" class="py-10 sm:py-14 bg-[#1A2B3C] text-white">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
        <!-- Cột thông tin tư vấn -->
        <div class="lg:col-span-5 space-y-4">
          <p class="text-xs font-bold uppercase tracking-widest text-amber-300">Tư vấn miễn phí 24/7</p>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold leading-snug">
            Đăng Ký Yêu Cầu Tư Vấn &amp; Nhận Báo Giá Chi Tiết
          </h2>
          <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
            Để lại thông tin diện tích đất, loại hình công trình và mức đầu tư dự kiến. Kiến trúc sư GoHome sẽ liên hệ tư vấn phương án thiết kế và gửi bảng khái toán chi tiết hoàn toàn miễn phí.
          </p>
          <div class="space-y-2.5 pt-2 text-xs sm:text-sm text-slate-200">
            <div class="flex items-start gap-2.5">
              <i class="fa-solid fa-phone-volume text-amber-400 mt-1"></i>
              <span>Hotline / Zalo: <strong class="text-white">0984 93 23 90</strong></span>
            </div>
            <div class="flex items-start gap-2.5">
              <i class="fa-solid fa-building text-amber-400 mt-1"></i>
              <span>Văn phòng: <strong class="text-white">126 Mẹ Thứ, Hòa Xuân, Đà Nẵng</strong></span>
            </div>
            <div class="flex items-start gap-2.5">
              <i class="fa-solid fa-location-dot text-amber-400 mt-1"></i>
              <span>Trụ sở: <strong class="text-white">09 Tùng Lâm 8, Hoà Xuân, Cẩm Lệ, Đà Nẵng</strong></span>
            </div>
          </div>
        </div>

        <!-- Cột Form -->
        <div class="lg:col-span-7">
          <form id="quote-request-form" class="bg-white text-slate-800 rounded-xl p-5 sm:p-7 shadow-xl space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1.5">Họ và tên *</label>
                <input id="q-name" name="name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-[#C85A17] focus:ring-2 focus:ring-[#C85A17]/20 outline-none" />
              </div>
              <div>
                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1.5">Số điện thoại *</label>
                <input id="q-phone" name="phone" type="tel" required placeholder="Ví dụ: 0984 93 23 90" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-[#C85A17] focus:ring-2 focus:ring-[#C85A17]/20 outline-none" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="q-type" class="block text-xs font-semibold text-slate-700 mb-1.5">Loại công trình</label>
                <select id="q-type" name="projectType" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 bg-white focus:border-[#C85A17] focus:ring-2 focus:ring-[#C85A17]/20 outline-none">
                  <option value="Nhà phố">Nhà phố</option>
                  <option value="Biệt thự">Biệt thự</option>
                  <option value="Khách sạn – Căn hộ cho thuê">Khách sạn – Căn hộ cho thuê</option>
                  <option value="Văn phòng">Văn phòng</option>
                  <option value="Cải tạo sửa chữa">Cải tạo sửa chữa</option>
                  <option value="Thiết kế kiến trúc">Thiết kế kiến trúc</option>
                  <option value="Thi công phần thô">Thi công phần thô</option>
                  <option value="Thi công hoàn thiện">Thi công hoàn thiện</option>
                  <option value="Xây nhà trọn gói">Xây nhà trọn gói</option>
                </select>
              </div>
              <div>
                <label for="q-budget" class="block text-xs font-semibold text-slate-700 mb-1.5">Mức đầu tư dự kiến</label>
                <select id="q-budget" name="budget" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 bg-white focus:border-[#C85A17] focus:ring-2 focus:ring-[#C85A17]/20 outline-none">
                  <option value="Chưa xác định">Chưa xác định</option>
                  <option value="Dưới 1 tỷ">Dưới 1 tỷ</option>
                  <option value="1 tỷ - 2 tỷ">1 tỷ – 2 tỷ</option>
                  <option value="2 tỷ - 3 tỷ">2 tỷ – 3 tỷ</option>
                  <option value="3 tỷ - 5 tỷ">3 tỷ – 5 tỷ</option>
                  <option value="Trên 5 tỷ">Trên 5 tỷ</option>
                </select>
              </div>
            </div>

            <div>
              <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1.5">Yêu cầu chi tiết (diện tích, số tầng, khu vực xây dựng...)</label>
              <textarea id="q-note" name="note" rows="3" placeholder="Ví dụ: Đất 5x20m tại Hòa Xuân, muốn xây nhà phố 3 tầng hiện đại..." class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-[#C85A17] focus:ring-2 focus:ring-[#C85A17]/20 outline-none"></textarea>
            </div>

            <div id="quote-feedback" class="hidden rounded-lg p-3 text-xs sm:text-sm font-medium"></div>

            <button type="submit" class="w-full py-3 px-6 rounded-lg bg-[#C85A17] hover:bg-[#A0440C] text-white font-bold text-sm uppercase tracking-wide shadow-md transition-all">
              Gửi Yêu Cầu Báo Giá Ngay
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       10. DANH MỤC CÁC ĐỐI TÁC TIÊU BIỂU
       ======================================================================== -->
  <section id="doi-tac" class="py-10 sm:py-12 bg-white border-b border-slate-100">
    <div class="flatsome-container">
      <div class="text-center mb-6">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Đối Tác Cung Ứng Vật Tư</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          GoHome hợp tác trực tiếp với các thương hiệu vật liệu xây dựng và nội thất hàng đầu đảm bảo chất lượng công trình bền vững.
        </p>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-3 sm:gap-4">
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#0055A5]">HÒA PHÁT</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Thép xây dựng</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#1B7A43]">SÔNG GIANH</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Xi măng PCB40</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#004B8D]">JOTUN</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Sơn nội ngoại thất</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#C8102E]">DULUX</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Sơn trang trí cao cấp</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#1A2B3C]">AN CƯỜNG</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Gỗ công nghiệp nội thất</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#B91C1C]">CADIVI</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Dây cáp điện dân dụng</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#0F4C81]">PANASONIC</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Thiết bị điện thông minh</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#1E3A8A]">TOTO</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Thiết bị vệ sinh</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#0E7490]">VIGLACERA</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Gạch ốp lát &amp; sứ vệ sinh</span>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 hover:border-[#C85A17] hover:bg-white py-4 px-3 flex flex-col items-center justify-center text-center transition-all">
          <span class="text-sm sm:text-base font-extrabold tracking-wide text-[#C85A17]">XINGFA</span>
          <span class="text-[11px] text-slate-500 mt-0.5">Nhôm kính cao cấp</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       11. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (Tin tức & Cẩm nang xây dựng)
       ======================================================================== -->
  <section id="tin-tuc" class="py-10 sm:py-14 bg-slate-50">
    <div class="flatsome-container">
      <div class="text-center mb-6 sm:mb-8">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Tin Tức &amp; Cẩm Nang Xây Dựng</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          Chia sẻ kiến thức kỹ thuật thi công, xu hướng thiết kế nhà phố hiện đại và kinh nghiệm xây dựng nhà ở tại Đà Nẵng.
        </p>
      </div>

      <div id="articles-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
        <!-- Bài viết được render tự động từ JS và có thể bấm đọc chi tiết -->
      </div>
    </div>
  </section>

  <!-- ========================================================================
       12. FANPAGE FACEBOOK & GOOGLE MAP TRỰC TIẾP TRÊN TRANG CHỦ
       ======================================================================== -->
  <section id="lien-he" class="py-10 sm:py-14 bg-white border-t border-slate-200">
    <div class="flatsome-container">
      <div class="text-center mb-6 sm:mb-8">
        <div class="section-title-bar">
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-[#1A2B3C] tracking-tight">Kết Nối Fanpage &amp; Bản Đồ Văn Phòng</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
          Theo dõi tiến độ thi công hàng ngày trên Fanpage GoHome hoặc ghé trực tiếp văn phòng tại Hòa Xuân, Đà Nẵng để được kiến trúc sư tư vấn.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">
        <!-- Cột trái: Fanpage Facebook xaydunggohome.vn -->
        <div class="lg:col-span-5 bg-slate-50 rounded-xl border border-slate-200 p-4 sm:p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-200">
              <div class="flex items-center gap-2.5">
                <span class="w-9 h-9 rounded-lg bg-[#1877F2] text-white flex items-center justify-center text-lg">
                  <i class="fa-brands fa-facebook-f"></i>
                </span>
                <div>
                  <h3 class="text-sm font-bold text-[#1A2B3C]">Fanpage Kiến Trúc &amp; Xây Dựng GoHome</h3>
                  <p class="text-[11px] text-slate-500">facebook.com/xaydunggohome.vn</p>
                </div>
              </div>
              <a href="https://www.facebook.com/xaydunggohome.vn" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold whitespace-nowrap transition-colors">
                Theo dõi
              </a>
            </div>

            <!-- Nhúng Facebook Page Plugin chính thức -->
            <div class="w-full rounded-lg overflow-hidden bg-white border border-slate-200">
              <iframe
                title="Fanpage Facebook Kiến Trúc và Xây Dựng GoHome"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fxaydunggohome.vn&tabs=timeline&width=500&height=340&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full h-[340px] border-0 block"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                loading="lazy"
              ></iframe>
            </div>
          </div>

          <div class="mt-3 pt-3 border-t border-slate-200 flex items-center justify-between text-xs text-slate-600">
            <span>Cập nhật công trình thực tế mỗi ngày</span>
            <a href="https://www.facebook.com/xaydunggohome.vn" target="_blank" rel="noopener noreferrer" class="font-semibold text-[#C85A17] hover:underline">
              Mở Fanpage <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-0.5"></i>
            </a>
          </div>
        </div>

        <!-- Cột phải: Google Map trực tiếp trên trang chủ (có nút chuyển 2 địa chỉ) -->
        <div class="lg:col-span-7 bg-slate-50 rounded-xl border border-slate-200 p-4 sm:p-5 flex flex-col justify-between">
          <div>
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-200">
              <div class="flex items-center gap-2.5">
                <span class="w-9 h-9 rounded-lg bg-[#C85A17] text-white flex items-center justify-center text-base">
                  <i class="fa-solid fa-map-location-dot"></i>
                </span>
                <div>
                  <h3 class="text-sm font-bold text-[#1A2B3C]">Bản Đồ Chỉ Đường GoHome Đà Nẵng</h3>
                  <p id="active-map-address" class="text-[11px] text-slate-500">Văn phòng: 126 Mẹ Thứ, Hòa Xuân, Đà Nẵng</p>
                </div>
              </div>

              <!-- Chuyển đổi nhanh bản đồ giữa Văn phòng & Trụ sở -->
              <div class="flex items-center gap-1.5">
                <button type="button" id="btn-map-vp" onclick="switchMapLocation('vp')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-[#C85A17] text-white whitespace-nowrap transition-colors">
                  VP: 126 Mẹ Thứ
                </button>
                <button type="button" id="btn-map-ts" onclick="switchMapLocation('ts')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-[#C85A17] whitespace-nowrap transition-colors">
                  Trụ sở: 09 Tùng Lâm 8
                </button>
              </div>
            </div>

            <!-- Khung Google Map tương tác -->
            <div class="w-full rounded-lg overflow-hidden bg-white border border-slate-200">
              <iframe
                id="google-map-iframe"
                title="Bản đồ Google Map Văn phòng Kiến Trúc và Xây Dựng GoHome Đà Nẵng"
                src="https://maps.google.com/maps?q=126%20M%E1%BA%B9%20Th%E1%BB%A9,%20H%C3%B2a%20Xu%C3%A2n,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                class="w-full h-[340px] border-0 block"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <div class="mt-3 pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
            <span><i class="fa-solid fa-clock text-[#C85A17] mr-1"></i>Giờ làm việc: Thứ 2 – Thứ 7 (08:00 – 17:30)</span>
            <a id="open-gmap-link" href="https://www.google.com/maps/search/?api=1&query=126+M%E1%BA%B9+Th%E1%BB%A9,+H%C3%B2a+Xu%C3%A2n,+C%E1%BA%A9m+L%E1%BB%87,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="font-semibold text-[#C85A17] hover:underline">
              Mở Google Maps chỉ đường <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-0.5"></i>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================
       13. FOOTER CHUẨN FLATSOME 3 CỘT
       ======================================================================== -->
  <footer class="bg-[#142230] text-slate-300 pt-10 pb-8 sm:pb-6 border-t-4 border-[#C85A17]">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-8 pb-8 border-b border-slate-700/70">
        <!-- Cột 1: Thông tin doanh nghiệp -->
        <div class="lg:col-span-5 space-y-3">
          <div class="flex items-center gap-3">
            <img
              src="https://lh3.googleusercontent.com/d/1UQTgsjKygWxOx3raSANrATh1I8LQX8wL=w300"
              data-drive-id="1UQTgsjKygWxOx3raSANrATh1I8LQX8wL"
              alt="Logo Kiến Trúc và Xây Dựng GoHome"
              class="h-10 w-auto object-contain bg-white rounded px-1.5 py-1"
              onerror="handleDriveImageError(this, 'GoHome')"
            />
            <div>
              <div class="text-white font-extrabold text-sm sm:text-base">CÔNG TY TNHH MTV KIẾN TRÚC &amp; XÂY DỰNG GOHOME</div>
              <div class="text-xs text-amber-300">Website: gohome.com • MST: 0402125055</div>
            </div>
          </div>

          <ul class="space-y-2 text-xs sm:text-[13px] pt-1">
            <li class="flex items-start gap-2.5">
              <i class="fa-solid fa-location-dot text-[#F59E0B] mt-1 w-4 text-center"></i>
              <span><strong>Trụ sở:</strong> 09 Tùng Lâm 8, Hoà Xuân, Cẩm Lệ, Đà Nẵng</span>
            </li>
            <li class="flex items-start gap-2.5">
              <i class="fa-solid fa-building text-[#F59E0B] mt-1 w-4 text-center"></i>
              <span><strong>Văn phòng:</strong> 126 Mẹ Thứ, Hòa Xuân, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-phone text-[#F59E0B] w-4 text-center"></i>
              <span><strong>Hotline / Zalo:</strong> <a href="tel:0984932390" class="text-white font-semibold hover:text-amber-300">0984 93 23 90</a></span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-brands fa-facebook text-[#F59E0B] w-4 text-center"></i>
              <a href="https://www.facebook.com/xaydunggohome.vn" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300">facebook.com/xaydunggohome.vn</a>
            </li>
          </ul>
        </div>

        <!-- Cột 2: Lĩnh vực hoạt động -->
        <div class="lg:col-span-3 space-y-3">
          <h4 class="text-white font-bold text-sm uppercase tracking-wider border-l-2 border-[#C85A17] pl-2.5">Lĩnh Vực Hoạt Động</h4>
          <ul class="space-y-2 text-xs sm:text-[13px]">
            <li><a href="#linh-vuc" class="hover:text-amber-300 transition-colors">Thiết kế Kiến trúc – Nội thất</a></li>
            <li><a href="#linh-vuc" class="hover:text-amber-300 transition-colors">Thi công xây dựng phần thô</a></li>
            <li><a href="#linh-vuc" class="hover:text-amber-300 transition-colors">Thi công hoàn thiện trọn gói</a></li>
            <li><a href="#linh-vuc" class="hover:text-amber-300 transition-colors">Thi công sản xuất nội thất</a></li>
            <li><a href="#bao-gia" class="hover:text-amber-300 transition-colors">Báo giá xây nhà Đà Nẵng</a></li>
            <li><a href="#tinh-du-toan" class="hover:text-amber-300 transition-colors">Tính dự toán xây dựng</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục công trình -->
        <div class="lg:col-span-4 space-y-3">
          <h4 class="text-white font-bold text-sm uppercase tracking-wider border-l-2 border-[#C85A17] pl-2.5">Danh Mục Công Trình</h4>
          <ul class="grid grid-cols-2 gap-2 text-xs sm:text-[13px]">
            <li><a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('nha-pho')" class="hover:text-amber-300 transition-colors">Thi công nhà phố</a></li>
            <li><a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('biet-thu')" class="hover:text-amber-300 transition-colors">Thi công biệt thự</a></li>
            <li><a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('can-ho')" class="hover:text-amber-300 transition-colors">Khách sạn – Căn hộ</a></li>
            <li><a href="#cong-trinh-thuc-te" onclick="selectConstructionCategory('van-phong')" class="hover:text-amber-300 transition-colors">Văn phòng hiện đại</a></li>
            <li><a href="#du-an-da-nang" class="hover:text-amber-300 transition-colors">Dự án tại Đà Nẵng</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition-colors">Cẩm nang xây dựng</a></li>
          </ul>
        </div>
      </div>

      <!-- Dòng bản quyền -->
      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <p>Copyright 2026 © <strong>Kiến Trúc &amp; Xây Dựng GoHome</strong> — <strong>gohome.com</strong></p>
        <p>Thiết kế kiến trúc &amp; thi công xây dựng uy tín tại Đà Nẵng</p>
      </div>
    </div>
  </footer>

  <!-- ========================================================================
       14. CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
           - GÓC DƯỚI BÊN PHẢI TRÊN CẢ ĐIỆN THOẠI & MÁY TÍNH, RỰC RỠ NỔI BẬT
       ======================================================================== -->
  <div class="fixed right-3 sm:right-4 bottom-4 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút lên đầu trang -->
    <button
      id="back-to-top-btn"
      type="button"
      onclick="window.scrollTo({ top: 0, behavior: 'smooth' })"
      aria-label="Lên đầu trang"
      class="hidden w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-[#1E1612]/90 hover:bg-[#B86E1D] text-white shadow-lg border-2 border-[#DDA13B]/70 items-center justify-center transition-all"
    >
      <i class="fa-solid fa-arrow-up text-xs sm:text-sm"></i>
    </button>

    <!-- Nút Facebook Fanpage nổi bật -->
    <a
      href="https://www.facebook.com/xaydunggohome.vn"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Kiến Trúc Xây Dựng GoHome"
      class="float-btn-fb group flex items-center gap-1.5 sm:gap-2 bg-gradient-to-r from-[#1877F2] to-[#2563EB] hover:from-blue-700 hover:to-blue-800 text-white rounded-full ring-2 ring-white/95 px-3 sm:px-4 py-2 sm:py-2.5 transition-all hover:-translate-y-0.5 active:scale-95"
    >
      <i class="fa-brands fa-facebook-f text-sm sm:text-base w-4 sm:w-5 h-4 sm:h-5 flex items-center justify-center"></i>
      <span class="text-[11px] sm:text-xs font-extrabold tracking-wide pr-0.5">Facebook</span>
    </a>

    <!-- Nút Zalo nổi bật -->
    <a
      href="https://zalo.me/0984932390"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0984 93 23 90"
      class="float-btn-zalo group flex items-center gap-1.5 sm:gap-2 bg-gradient-to-r from-[#0068FF] to-[#0091FF] hover:from-[#0054CC] hover:to-[#0068FF] text-white rounded-full ring-2 ring-white/95 px-3 sm:px-4 py-2 sm:py-2.5 transition-all hover:-translate-y-0.5 active:scale-95"
    >
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-black text-[9px] sm:text-[10px] flex items-center justify-center leading-none flex-shrink-0">Zalo</span>
      <span class="text-[11px] sm:text-xs font-extrabold tracking-wide pr-0.5">Chat Zalo</span>
    </a>

    <!-- Nút Hotline nổi bật nhất với hiệu ứng rung & hào quang đỏ -->
    <a
      href="tel:0984932390"
      aria-label="Gọi Hotline 0984 93 23 90"
      class="hotline-pulse float-btn-hotline relative flex items-center gap-1.5 sm:gap-2 bg-gradient-to-r from-[#DC2626] to-[#EF4444] hover:from-red-700 hover:to-red-600 text-white rounded-full ring-2 ring-white px-3.5 sm:px-4 py-2.5 transition-all hover:-translate-y-0.5 active:scale-95"
    >
      <i class="fa-solid fa-phone-volume icon-ring-anim text-sm sm:text-base w-4 sm:w-5 h-4 sm:h-5 flex items-center justify-center"></i>
      <span class="text-[11px] sm:text-xs font-extrabold tracking-wide pr-0.5">0984 93 23 90</span>
    </a>
  </div>

  <!-- ========================================================================
       15. MODAL XEM CHI TIẾT ẢNH CÔNG TRÌNH / BÀI VIẾT (Không dùng alert)
       ======================================================================== -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/75 p-3 sm:p-6 backdrop-blur-xs" onclick="if(event.target === this) closeDetailModal()">
    <div class="bg-white rounded-xl max-w-3xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200">
      <div class="flex items-center justify-between px-4 sm:px-6 py-3.5 border-b border-slate-200 sticky top-0 bg-white z-10">
        <h3 id="modal-title" class="text-sm sm:text-base font-bold text-[#1A2B3C] pr-4 leading-snug">Chi tiết công trình</h3>
        <button type="button" onclick="closeDetailModal()" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center flex-shrink-0" aria-label="Đóng cửa sổ">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modal-body" class="p-4 sm:p-6 space-y-4">
        <!-- Nội dung chi tiết render động -->
      </div>
    </div>
  </div>

  <!-- ========================================================================
       JAVASCRIPT: DỮ LIỆU THỰC TẾ, SLIDER, LỌC DANH MỤC, FORM & MODAL
       ======================================================================== -->
  <script>
    /* ------------------------------------------------------------------------
       HERO SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG MOBILE
       ------------------------------------------------------------------------ */
    let currentSlide = 0;
    let sliderTimer = null;

    function showHeroSlide(index) {
      const slides = document.querySelectorAll('.hero-slide');
      const dots = document.querySelectorAll('.hero-dot');
      if (!slides.length) return;

      currentSlide = (index + slides.length) % slides.length;

      slides.forEach((slide, i) => {
        slide.classList.toggle('active', i === currentSlide);
      });

      dots.forEach((dot, i) => {
        if (i === currentSlide) {
          dot.classList.add('w-7', 'bg-[#B86E1D]');
          dot.classList.remove('w-2.5', 'bg-stone-300');
        } else {
          dot.classList.remove('w-7', 'bg-[#B86E1D]');
          dot.classList.add('w-2.5', 'bg-stone-300');
        }
      });
    }

    function startHeroAutoSlide() {
      stopHeroAutoSlide();
      // Tự động trượt 2 banner mỗi 3 giây
      sliderTimer = setInterval(() => {
        showHeroSlide(currentSlide + 1);
      }, 3000);
    }

    function stopHeroAutoSlide() {
      if (sliderTimer) {
        clearInterval(sliderTimer);
        sliderTimer = null;
      }
    }

    /* ------------------------------------------------------------------------
       CHỨC NĂNG TÌM KIẾM NHANH TRÊN HEADER (TÌM CÔNG TRÌNH, DỰ ÁN, BÀI VIẾT)
       ------------------------------------------------------------------------ */
    function normalizeText(str) {
      return (str || '')
        .toLowerCase()
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .replace(/đ/g, 'd');
    }

    function performHeaderSearch(rawQuery) {
      const box = document.getElementById('search-results-box');
      if (!box) return;

      const keyword = normalizeText(rawQuery.trim());
      if (!keyword) {
        box.classList.add('hidden');
        box.innerHTML = '';
        return;
      }

      const matches = [];

      constructionProjects.forEach((item, idx) => {
        const hay = normalizeText(item.title + ' ' + item.categoryLabel + ' ' + item.location + ' ' + item.scope);
        if (hay.includes(keyword)) {
          matches.push({
            type: 'Công trình thực tế',
            title: item.title,
            sub: item.location,
            action: `openProjectModal('construction', ${idx}); hideHeaderSearch();`
          });
        }
      });

      danangProjects.forEach((item, idx) => {
        const hay = normalizeText(item.title + ' ' + item.location + ' ' + item.scope);
        if (hay.includes(keyword)) {
          matches.push({
            type: 'Dự án Đà Nẵng',
            title: item.title,
            sub: item.location,
            action: `openProjectModal('danang', ${idx}); hideHeaderSearch();`
          });
        }
      });

      articles.forEach((post, idx) => {
        const hay = normalizeText(post.title + ' ' + post.excerpt);
        if (hay.includes(keyword)) {
          matches.push({
            type: 'Bài viết',
            title: post.title,
            sub: post.date,
            action: `openArticleModal(${idx}); hideHeaderSearch();`
          });
        }
      });

      if (keyword.includes('bao gia') || keyword.includes('gia')) {
        matches.unshift({
          type: 'Mục trang chủ',
          title: 'Bảng Báo Giá Thiết Kế & Thi Công Trọn Gói GoHome',
          sub: 'Chuyển tới bảng báo giá chi tiết',
          action: `document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' }); hideHeaderSearch();`
        });
      }

      if (keyword.includes('du toan') || keyword.includes('tinh') || keyword.includes('chi phi')) {
        matches.unshift({
          type: 'Công cụ',
          title: 'Công Cụ Tính Dự Toán Chi Phí Xây Dựng Online',
          sub: 'Ước tính nhanh diện tích và tổng chi phí xây dựng',
          action: `document.getElementById('tinh-du-toan').scrollIntoView({ behavior: 'smooth' }); hideHeaderSearch();`
        });
      }

      if (!matches.length) {
        box.innerHTML = '<div class="p-3.5 text-xs text-stone-500 text-center">Không tìm thấy kết quả phù hợp cho "<strong>' + rawQuery.replace(/</g, '&lt;') + '</strong>".</div>';
      } else {
        box.innerHTML = matches.slice(0, 8).map(m => `
          <button type="button" onclick="${m.action}" class="w-full text-left px-3.5 py-2.5 hover:bg-[#FCF6EC] transition-colors flex flex-col gap-0.5">
            <span class="text-[10px] font-bold uppercase tracking-wide text-[#B86E1D]">${m.type}</span>
            <span class="text-xs sm:text-sm font-semibold text-[#1E1612] leading-snug">${m.title}</span>
            <span class="text-[11px] text-stone-500">${m.sub}</span>
          </button>
        `).join('');
      }

      box.classList.remove('hidden');
    }

    function hideHeaderSearch() {
      const box = document.getElementById('search-results-box');
      if (box) box.classList.add('hidden');
    }

    /* ------------------------------------------------------------------------
       XỬ LÝ TẢI ẢNH DỰ PHÒNG NẾU LINK CHÍNH GẶP LỖI
       ------------------------------------------------------------------------ */
    function handleDriveImageError(img, label) {
      if (!img) return;
      const step = parseInt(img.getAttribute('data-fallback-step') || '0', 10);
      const driveId = img.getAttribute('data-drive-id');
      const customFallback = img.getAttribute('data-fallback-url');

      if (customFallback && step === 0) {
        img.setAttribute('data-fallback-step', '3');
        img.src = customFallback;
      } else if (driveId && step === 0) {
        img.setAttribute('data-fallback-step', '1');
        img.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1200';
      } else if (driveId && step === 1) {
        img.setAttribute('data-fallback-step', '2');
        img.src = 'https://drive.google.com/uc?export=view&id=' + driveId;
      } else {
        img.onerror = null;
        img.src = 'https://placehold.co/800x600/1E1612/DDA13B?text=' + (label || 'GoHome');
      }
    }

    function driveImgUrl(id, width) {
      return 'https://lh3.googleusercontent.com/d/' + id + '=w' + (width || 900);
    }

    function getProjectImgSrc(item, width) {
      if (item && item.customUrl) return item.customUrl;
      return driveImgUrl(item.id, width || 900);
    }

    /* ------------------------------------------------------------------------
       DỮ LIỆU 9 ẢNH CÔNG TRÌNH THỰC TẾ THI CÔNG XÂY DỰNG (Đúng 9 link Drive)
       ------------------------------------------------------------------------ */
    const constructionProjects = [
      {
        id: '13S9xBPbSGKY6Kmr5Mc0x4Dk-1CdozBlz',
        title: 'Thi Công Trọn Gói Nhà Phố Hiện Đại 3 Tầng',
        category: 'nha-pho',
        categoryLabel: 'Nhà phố',
        location: 'Hòa Xuân, Cẩm Lệ, Đà Nẵng',
        scope: 'Thiết kế & Thi công trọn gói chìa khóa trao tay'
      },
      {
        id: '1taZEEvo_cWqkQxBcCPhpoDRIIMQ-50eR',
        title: 'Thi Công Kết Cấu Phần Thô Nhà Phố Liền Kề',
        category: 'nha-pho',
        categoryLabel: 'Nhà phố',
        location: 'Nam Hòa Xuân, Đà Nẵng',
        scope: 'Thi công phần thô & nhân công hoàn thiện chuẩn kỹ thuật'
      },
      {
        id: '1Y1HUmEwHLU9YbOhwPzHpFwKQecXvLhUv',
        title: 'Thi Công Hoàn Thiện Biệt Thự Hiện Đại 2 Mặt Tiền',
        category: 'biet-thu',
        categoryLabel: 'Biệt thự',
        location: 'Quận Ngũ Hành Sơn, Đà Nẵng',
        scope: 'Thiết kế kiến trúc & thi công hoàn thiện trọn gói'
      },
      {
        id: '1Wlhms5ZB_mL9OptenKvrBS-rGCP2xU1_a',
        customUrl: 'https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?auto=format&fit=crop&w=1000&q=80',
        fallbackUrl: 'https://images.pexels.com/photos/276724/pexels-photo-276724.jpeg?auto=compress&cs=tinysrgb&w=1000',
        title: 'Thi Công Căn Hộ Dịch Vụ Cho Thuê Cao Cấp',
        category: 'can-ho',
        categoryLabel: 'Khách sạn – Căn hộ',
        location: 'Quận Sơn Trà, Đà Nẵng',
        scope: 'Thi công phần thô, hoàn thiện & lắp đặt nội thất căn hộ'
      },
      {
        id: '1bRJmtvTDnszz8dMG3_a3Z8hoL5igG-hO',
        title: 'Thi Công Nhà Phố 4 Tầng Kết Hợp Kinh Doanh',
        category: 'nha-pho',
        categoryLabel: 'Nhà phố',
        location: 'Quận Hải Châu, Đà Nẵng',
        scope: 'Thi công xây dựng trọn gói theo bản vẽ kiến trúc'
      },
      {
        id: '1_0OVVXoqQgYvoVEaZSC5iZh_SKGBbr-t',
        title: 'Thi Công Ngoại Thất & Nội Thất Biệt Thự Sân Vườn',
        category: 'biet-thu',
        categoryLabel: 'Biệt thự',
        location: 'Khu Đảo VIP Hòa Xuân, Đà Nẵng',
        scope: 'Hoàn thiện kiến trúc mặt tiền và nội thất gỗ cao cấp'
      },
      {
        id: '1UB12E_spzIvo7TNREjBJXUV9o_HVWOv_',
        title: 'Thi Công Khách Sạn Mini & Căn Hộ Nghỉ Dưỡng',
        category: 'can-ho',
        categoryLabel: 'Khách sạn – Căn hộ',
        location: 'Khu vực Biển Mỹ Khê, Đà Nẵng',
        scope: 'Thiết kế & thi công trọn gói khách sạn căn hộ'
      },
      {
        id: '1wHGqk7znpnGmrOjz4_EdpHnHK8xKyxkT',
        title: 'Thiết Kế & Thi Công Văn Phòng Kết Hợp Nhà Ở',
        category: 'van-phong',
        categoryLabel: 'Văn phòng',
        location: 'Quận Cẩm Lệ, Đà Nẵng',
        scope: 'Thi công trọn gói không gian làm việc hiện đại'
      },
      {
        id: '1-eBgG9wF3I6_gyPir2CmCnwJg4sP7Bnn',
        title: 'Bàn Giao Công Trình Nhà Phố Hoàn Thiện Chìa Khóa Trao Tay',
        category: 'nha-pho',
        categoryLabel: 'Nhà phố',
        location: 'Quận Liên Chiểu, Đà Nẵng',
        scope: 'Thi công hoàn thiện và bàn giao đưa vào sử dụng'
      }
    ];

    /* ------------------------------------------------------------------------
       DỮ LIỆU 10 ẢNH DỰ ÁN TẠI ĐÀ NẴNG (Đúng 10 link Drive)
       ------------------------------------------------------------------------ */
    const danangProjects = [
      {
        id: '157Suq0BLEh2zFs3X-uaNTN-ARDWhfjfT',
        title: 'Nhà Phố Hiện Đại – Khu Đô Thị Hòa Xuân, Đà Nẵng',
        location: 'Hòa Xuân, Cẩm Lệ, Đà Nẵng',
        scope: 'Thiết kế kiến trúc & thi công trọn gói'
      },
      {
        id: '1FVfIU7HJM8cAb-lO7wnjGvji6ZEvl7ff',
        title: 'Biệt Thự Hiện Đại – Khu Nam Hòa Xuân, Đà Nẵng',
        location: 'Nam Hòa Xuân, Ngũ Hành Sơn, Đà Nẵng',
        scope: 'Thiết kế kiến trúc, nội thất & thi công hoàn thiện'
      },
      {
        id: '1wkzckXZhRrWh3V2GIOfdqBmOwQTBVFhz',
        title: 'Nhà Phố 3 Tầng Tối Giản – Quận Hải Châu, Đà Nẵng',
        location: 'Quận Hải Châu, Đà Nẵng',
        scope: 'Thi công phần thô và hoàn thiện mặt tiền'
      },
      {
        id: '1I7lc3ghS0tyqh6Pq3xsZTidKsr0oT-8k',
        title: 'Căn Hộ Dịch Vụ Biển – Quận Sơn Trà, Đà Nẵng',
        location: 'Quận Sơn Trà, Đà Nẵng',
        scope: 'Thiết kế & thi công trọn gói căn hộ cho thuê'
      },
      {
        id: '1Q8VoCbT7s09UNaoI8GNcYdvKpJ2wz78N',
        title: 'Nhà Phố Văn Phòng – Khu Nam Việt Á, Đà Nẵng',
        location: 'Nam Việt Á, Ngũ Hành Sơn, Đà Nẵng',
        scope: 'Thiết kế & thi công nhà phố kết hợp văn phòng'
      },
      {
        id: '1tkQlfZJTkaSunwOIMhfnzkEG2YHwxhML',
        title: 'Biệt Thự Phố Sân Vườn – Quận Cẩm Lệ, Đà Nẵng',
        location: 'Quận Cẩm Lệ, Đà Nẵng',
        scope: 'Thi công xây dựng trọn gói và cảnh quan'
      },
      {
        id: '1An7LyMVwj3rhKZlsVnYQ2UrLe48IeTBF',
        title: 'Nhà Phố Mái Bằng Hiện Đại – Khu Phước Lý, Đà Nẵng',
        location: 'Phước Lý, Liên Chiểu, Đà Nẵng',
        scope: 'Thiết kế kiến trúc & xây nhà chìa khóa trao tay'
      },
      {
        id: '1R1Da04pAYI9-NJz1IsAfa7pVKkuK7J-A',
        title: 'Khách Sạn Boutique & Căn Hộ – Ven Biển Đà Nẵng',
        location: 'Sơn Trà – Ngũ Hành Sơn, Đà Nẵng',
        scope: 'Thi công hoàn thiện kiến trúc và nội thất'
      },
      {
        id: '1FdQEsiEBrIW5TiN22dvzV5g6amDPp-80',
        title: 'Nhà Phố Mặt Tiền Xanh – Đảo VIP Hòa Xuân, Đà Nẵng',
        location: 'Đảo VIP Hòa Xuân, Cẩm Lệ, Đà Nẵng',
        scope: 'Thiết kế kiến trúc thông gió tự nhiên & thi công'
      },
      {
        id: '1So_3V4rw1y7lHegiIkYmh2Z9UIdozAL4',
        title: 'Hoàn Thiện Nội Thất Nhà Phố – Quận Thanh Khê, Đà Nẵng',
        location: 'Quận Thanh Khê, Đà Nẵng',
        scope: 'Thiết kế 3D & thi công hoàn thiện nội thất trọn gói'
      }
    ];

    /* ------------------------------------------------------------------------
       DỮ LIỆU BÀI VIẾT TRANG CHỦ (Cẩm nang & Tin tức xây dựng)
       ------------------------------------------------------------------------ */
    const articles = [
      {
        imgId: '13S9xBPbSGKY6Kmr5Mc0x4Dk-1CdozBlz',
        date: '10/12/2026',
        title: 'Kinh nghiệm xây nhà trọn gói tại Đà Nẵng tối ưu chi phí, không phát sinh',
        excerpt: 'Hướng dẫn chi tiết cách chuẩn bị hồ sơ thiết kế, lựa chọn chủng loại vật tư và kiểm soát hợp đồng xây nhà chìa khóa trao tay.',
        content: 'Xây nhà trọn gói là giải pháp được nhiều gia chủ tại Đà Nẵng lựa chọn nhờ tiết kiệm thời gian và kiểm soát ngân sách hiệu quả. Để tránh phát sinh chi phí, chủ đầu tư nên hoàn chỉnh bản vẽ thiết kế kiến trúc – kết cấu – điện nước ngay từ đầu, thống nhất bảng vật tư phần thô và hoàn thiện rõ thương hiệu, đồng thời lựa chọn nhà thầu có kỹ sư giám sát trực tiếp tại công trình như GoHome.'
      },
      {
        imgId: '1taZEEvo_cWqkQxBcCPhpoDRIIMQ-50eR',
        date: '05/12/2026',
        title: 'Hướng dẫn bảo dưỡng bê tông móng và sàn đúng kỹ thuật thi công',
        excerpt: 'Quy trình tưới nước giữ ẩm cho bê tông trong 7 ngày đầu giúp tăng cường độ chịu lực và hạn chế nứt chân chim cho công trình.',
        content: 'Trong kết cấu nhà phố và biệt thự, công đoạn bảo dưỡng bê tông sau khi đổ đóng vai trò cực kỳ quan trọng. Sau 4–6 giờ đổ bê tông, cần tiến hành che phủ và tưới nước giữ ẩm liên tục, đặc biệt trong điều kiện thời tiết nắng gió tại miền Trung và Đà Nẵng. Quy trình chuẩn giúp bê tông đạt mác thiết kế, chống thấm tốt và nâng cao tuổi thọ ngôi nhà hàng chục năm.'
      },
      {
        imgId: '157Suq0BLEh2zFs3X-uaNTN-ARDWhfjfT',
        date: '28/11/2026',
        title: 'Xu hướng thiết kế nhà phố hiện đại kết hợp không gian xanh tại Hòa Xuân',
        excerpt: 'Giải pháp giếng trời, mặt tiền lam chắn nắng và vật liệu bền màu giúp ngôi nhà luôn mát mẻ giữa khí hậu nhiệt đới Đà Nẵng.',
        content: 'Các lô đất nhà phố tại khu đô thị Hòa Xuân, Nam Hòa Xuân thường có mặt tiền 5m và chiều sâu 20m. Xu hướng thiết kế hiện đại của GoHome tập trung vào bố trí giếng trời giữa nhà kết hợp khoảng lùi sân trước – sân sau, hệ cửa kính khung nhôm lớn đón gió tự nhiên và mảng xanh ban công giúp giảm bức xạ nhiệt và mang lại không gian sống thư thái cho gia đình.'
      },
      {
        imgId: '1So_3V4rw1y7lHegiIkYmh2Z9UIdozAL4',
        date: '19/11/2026',
        title: '03 lưu ý quan trọng về pháp lý và xin giấy phép xây dựng trước khi khởi công',
        excerpt: 'Nắm rõ mật độ xây dựng, khoảng lùi, chiều cao tầng tối đa và hồ sơ cần chuẩn bị để quá trình cấp phép diễn ra suôn sẻ.',
        content: 'Trước khi khởi công xây dựng tại Đà Nẵng, chủ đầu tư cần kiểm tra quy hoạch chi tiết khu vực, chỉ giới xây dựng, chiều cao tầng cho phép và chuẩn bị đầy đủ sổ đỏ, bản vẽ thiết kế xin phép. Khi ký hợp đồng thiết kế và thi công trọn gói cùng Kiến Trúc & Xây Dựng GoHome, đội ngũ của chúng tôi sẽ hỗ trợ trọn gói thủ tục xin cấp phép xây dựng nhanh chóng và đúng quy định.'
      }
    ];

    /* ------------------------------------------------------------------------
       RENDER CÔNG TRÌNH THỰC TẾ (Không nhãn dán trên ảnh, tên đầy đủ 2 cột mobile)
       ------------------------------------------------------------------------ */
    function renderConstructionProjects(category) {
      const grid = document.getElementById('construction-grid');
      if (!grid) return;

      const filtered = category === 'all'
        ? constructionProjects
        : constructionProjects.filter(item => item.category === category);

      grid.innerHTML = filtered.map((item, idx) => `
        <article
          onclick="openProjectModal('construction', ${constructionProjects.indexOf(item)})"
          class="project-card cursor-pointer bg-white rounded-xl overflow-hidden border border-slate-200/90 hover:border-[#C85A17] hover:shadow-md transition-all flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="${getProjectImgSrc(item, 800)}"
              data-drive-id="${item.id}"
              data-fallback-url="${item.fallbackUrl || ''}"
              alt="${item.title}"
              loading="lazy"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, 'Cong+Trinh+GoHome')"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-1.5">
            <h3 class="text-xs sm:text-sm font-bold text-[#1A2B3C] leading-snug break-words">
              ${item.title}
            </h3>
            <p class="text-[11px] sm:text-xs text-slate-500 flex items-center gap-1 break-words">
              <i class="fa-solid fa-location-dot text-[#C85A17] text-[10px] flex-shrink-0"></i>
              <span>${item.location}</span>
            </p>
          </div>
        </article>
      `).join('');
    }

    function selectConstructionCategory(category) {
      renderConstructionProjects(category);
      document.querySelectorAll('.cat-filter-btn').forEach(btn => {
        if (btn.getAttribute('data-cat') === category) {
          btn.classList.add('active');
        } else {
          btn.classList.remove('active');
        }
      });
    }

    /* ------------------------------------------------------------------------
       RENDER 10 DỰ ÁN TẠI ĐÀ NẴNG (2 cột trên điện thoại, không nhãn dán)
       ------------------------------------------------------------------------ */
    function renderDanangProjects() {
      const grid = document.getElementById('danang-projects-grid');
      if (!grid) return;

      grid.innerHTML = danangProjects.map((item, index) => `
        <article
          onclick="openProjectModal('danang', ${index})"
          class="project-card cursor-pointer bg-white rounded-xl overflow-hidden border border-slate-200/90 hover:border-[#C85A17] hover:shadow-md transition-all flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="${driveImgUrl(item.id, 800)}"
              data-drive-id="${item.id}"
              alt="${item.title}"
              loading="lazy"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, 'Du+An+Da+Nang')"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-1">
            <h3 class="text-xs sm:text-[13px] font-bold text-[#1A2B3C] leading-snug break-words">
              ${item.title}
            </h3>
            <p class="text-[11px] text-slate-500 break-words">
              <i class="fa-solid fa-location-dot text-[#C85A17] text-[10px] mr-1"></i>${item.location}
            </p>
          </div>
        </article>
      `).join('');
    }

    /* ------------------------------------------------------------------------
       RENDER BÀI VIẾT TRANG CHỦ
       ------------------------------------------------------------------------ */
    function renderArticles() {
      const grid = document.getElementById('articles-grid');
      if (!grid) return;

      grid.innerHTML = articles.map((post, index) => `
        <article
          onclick="openArticleModal(${index})"
          class="project-card cursor-pointer bg-white rounded-xl overflow-hidden border border-slate-200/90 hover:border-[#C85A17] hover:shadow-md transition-all flex flex-col"
        >
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
            <img
              src="${driveImgUrl(post.imgId, 700)}"
              data-drive-id="${post.imgId}"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, 'Tin+Tuc+GoHome')"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between gap-2">
            <div>
              <div class="text-[11px] text-slate-400 font-medium mb-1">
                <i class="fa-regular fa-calendar mr-1"></i>${post.date}
              </div>
              <h3 class="text-sm font-bold text-[#1A2B3C] leading-snug mb-1.5 break-words">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
            <div class="pt-1 text-xs font-semibold text-[#C85A17] inline-flex items-center gap-1">
              <span>Đọc chi tiết</span>
              <i class="fa-solid fa-arrow-right text-[10px]"></i>
            </div>
          </div>
        </article>
      `).join('');
    }

    /* ------------------------------------------------------------------------
       CHUYỂN ĐỔI BẢN ĐỒ GOOGLE MAP GIỮA VĂN PHÒNG & TRỤ SỞ
       ------------------------------------------------------------------------ */
    function switchMapLocation(type) {
      const iframe = document.getElementById('google-map-iframe');
      const addressEl = document.getElementById('active-map-address');
      const openLink = document.getElementById('open-gmap-link');
      const btnVp = document.getElementById('btn-map-vp');
      const btnTs = document.getElementById('btn-map-ts');

      if (type === 'vp') {
        const query = encodeURIComponent('126 Mẹ Thứ, Hòa Xuân, Cẩm Lệ, Đà Nẵng');
        iframe.src = 'https://maps.google.com/maps?q=' + query + '&t=&z=16&ie=UTF8&iwloc=&output=embed';
        addressEl.textContent = 'Văn phòng: 126 Mẹ Thứ, Hòa Xuân, Đà Nẵng';
        openLink.href = 'https://www.google.com/maps/search/?api=1&query=' + query;

        btnVp.className = 'px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-[#C85A17] text-white whitespace-nowrap transition-colors';
        btnTs.className = 'px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-[#C85A17] whitespace-nowrap transition-colors';
      } else {
        const query = encodeURIComponent('09 Tùng Lâm 8, Hoà Xuân, Cẩm Lệ, Đà Nẵng');
        iframe.src = 'https://maps.google.com/maps?q=' + query + '&t=&z=16&ie=UTF8&iwloc=&output=embed';
        addressEl.textContent = 'Trụ sở: 09 Tùng Lâm 8, Hoà Xuân, Cẩm Lệ, Đà Nẵng';
        openLink.href = 'https://www.google.com/maps/search/?api=1&query=' + query;

        btnTs.className = 'px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-[#C85A17] text-white whitespace-nowrap transition-colors';
        btnVp.className = 'px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-[#C85A17] whitespace-nowrap transition-colors';
      }
    }

    /* ------------------------------------------------------------------------
       MODAL XEM CHI TIẾT CÔNG TRÌNH & BÀI VIẾT
       ------------------------------------------------------------------------ */
    function openProjectModal(source, index) {
      const item = source === 'construction' ? constructionProjects[index] : danangProjects[index];
      if (!item) return;

      document.getElementById('modal-title').textContent = item.title;
      document.getElementById('modal-body').innerHTML = `
        <div class="rounded-lg overflow-hidden bg-slate-100 border border-slate-200">
          <img
            src="${getProjectImgSrc(item, 1400)}"
            data-drive-id="${item.id}"
            data-fallback-url="${item.fallbackUrl || ''}"
            alt="${item.title}"
            class="w-full max-h-[60vh] object-contain mx-auto bg-slate-900"
            onerror="handleDriveImageError(this, 'GoHome+Project')"
          />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs sm:text-sm bg-slate-50 p-4 rounded-lg border border-slate-200">
          <div><span class="text-slate-500">Đơn vị thực hiện:</span> <strong class="text-[#1A2B3C]">Kiến Trúc &amp; Xây Dựng GoHome</strong></div>
          <div><span class="text-slate-500">Địa điểm:</span> <strong class="text-[#1A2B3C]">${item.location}</strong></div>
          <div class="sm:col-span-2"><span class="text-slate-500">Hạng mục:</span> <strong class="text-[#1A2B3C]">${item.scope}</strong></div>
        </div>
        <div class="flex flex-wrap items-center justify-end gap-2.5 pt-1">
          <a href="tel:0984932390" class="px-4 py-2.5 rounded-lg bg-[#1A2B3C] hover:bg-slate-800 text-white text-xs sm:text-sm font-semibold inline-flex items-center gap-2">
            <i class="fa-solid fa-phone"></i> Gọi 0984 93 23 90
          </a>
          <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-4 py-2.5 rounded-lg bg-[#C85A17] hover:bg-[#A0440C] text-white text-xs sm:text-sm font-semibold">
            Yêu cầu báo giá mẫu này
          </a>
        </div>
      `;

      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function openArticleModal(index) {
      const post = articles[index];
      if (!post) return;

      document.getElementById('modal-title').textContent = post.title;
      document.getElementById('modal-body').innerHTML = `
        <div class="rounded-lg overflow-hidden bg-slate-100 border border-slate-200">
          <img
            src="${driveImgUrl(post.imgId, 1200)}"
            data-drive-id="${post.imgId}"
            alt="${post.title}"
            class="w-full max-h-[340px] object-cover"
            onerror="handleDriveImageError(this, 'Tin+Tuc+GoHome')"
          />
        </div>
        <div class="text-xs text-slate-500"><i class="fa-regular fa-calendar mr-1"></i>Ngày đăng: ${post.date} • Kiến Trúc &amp; Xây Dựng GoHome</div>
        <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
        <div class="bg-[#FFF6F0] border border-[#C85A17]/30 rounded-lg p-4 text-xs sm:text-sm text-slate-700">
          Quý khách cần tư vấn trực tiếp về thiết kế &amp; báo giá thi công tại Đà Nẵng? Liên hệ Hotline/Zalo: <strong class="text-[#C85A17]">0984 93 23 90</strong> hoặc ghé văn phòng <strong>126 Mẹ Thứ, Hòa Xuân, Đà Nẵng</strong>.
        </div>
      `;

      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    /* ------------------------------------------------------------------------
       MOBILE DRAWER MENU
       ------------------------------------------------------------------------ */
    function openMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
      document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
      document.body.style.overflow = 'hidden';
    }

    function closeMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.add('hidden');
      document.getElementById('mobile-drawer').classList.add('-translate-x-full');
      document.body.style.overflow = '';
    }

    /* ------------------------------------------------------------------------
       ĐIỀN SẴN LOẠI CÔNG TRÌNH TỪ BẢNG BÁO GIÁ & XỬ LÝ FORM
       ------------------------------------------------------------------------ */
    function prefillQuoteType(typeName) {
      const select = document.getElementById('q-type');
      if (!select) return;
      for (let i = 0; i < select.options.length; i++) {
        if (select.options[i].value === typeName) {
          select.selectedIndex = i;
          break;
        }
      }
    }

    /* ------------------------------------------------------------------------
       CÔNG CỤ TÍNH DỰ TOÁN CHI PHÍ XÂY DỰNG ONLINE
       ------------------------------------------------------------------------ */
    function formatVND(amount) {
      return Math.round(amount).toLocaleString('vi-VN');
    }

    function calculateEstimate() {
      const widthEl = document.getElementById('est-width');
      const lengthEl = document.getElementById('est-length');
      const floorsEl = document.getElementById('est-floors');
      const packageEl = document.getElementById('est-package');
      const foundationEl = document.getElementById('est-foundation');
      const roofEl = document.getElementById('est-roof');
      const tumEl = document.getElementById('est-tum');

      if (!widthEl || !lengthEl || !floorsEl || !packageEl) return;

      const width = Math.max(1, parseFloat(widthEl.value) || 5);
      const length = Math.max(1, parseFloat(lengthEl.value) || 20);
      const floors = Math.max(1, parseInt(floorsEl.value, 10) || 1);
      const unitPrice = parseFloat(packageEl.value) || 5800000;
      const foundationFactor = parseFloat(foundationEl.value) || 0.5;
      const roofFactor = parseFloat(roofEl.value) || 0.5;
      const tumFactor = parseFloat(tumEl.value) || 0;

      const baseArea = width * length;
      const foundationArea = baseArea * foundationFactor;
      const floorsArea = baseArea * floors;
      const roofAndTumArea = baseArea * (roofFactor + tumFactor);
      const totalArea = foundationArea + floorsArea + roofAndTumArea;
      const totalCost = totalArea * unitPrice;

      document.getElementById('res-dim').textContent = width + 'm × ' + length + 'm';
      document.getElementById('res-base-area').textContent = baseArea.toFixed(1).replace(/\.0$/, '') + ' m²';
      document.getElementById('res-foundation-area').textContent = foundationArea.toFixed(1).replace(/\.0$/, '') + ' m²';
      document.getElementById('res-floors-lbl').textContent = floors + ' tầng';
      document.getElementById('res-floors-area').textContent = floorsArea.toFixed(1).replace(/\.0$/, '') + ' m²';
      document.getElementById('res-roof-area').textContent = roofAndTumArea.toFixed(1).replace(/\.0$/, '') + ' m²';
      document.getElementById('res-total-area').textContent = totalArea.toFixed(1).replace(/\.0$/, '') + ' m²';
      document.getElementById('res-unit-price').textContent = formatVND(unitPrice) + ' đ/m²';
      document.getElementById('res-total-cost').textContent = formatVND(totalCost) + ' VNĐ';
    }

    function sendEstimateToForm() {
      const type = document.getElementById('est-type').value;
      const pkgSelect = document.getElementById('est-package');
      const pkgName = pkgSelect.options[pkgSelect.selectedIndex].getAttribute('data-name') || pkgSelect.options[pkgSelect.selectedIndex].text;
      const dim = document.getElementById('res-dim').textContent;
      const floors = document.getElementById('res-floors-lbl').textContent;
      const totalArea = document.getElementById('res-total-area').textContent;
      const totalCost = document.getElementById('res-total-cost').textContent;

      const noteEl = document.getElementById('q-note');
      if (noteEl) {
        noteEl.value = 'Yêu cầu báo giá theo dự toán: ' + type + ' (' + dim + ', ' + floors + '), ' + pkgName + '. Tổng diện tích quy đổi: ' + totalArea + ' — Dự toán tham khảo: ' + totalCost + '.';
      }

      if (pkgName.indexOf('phần thô') !== -1) {
        prefillQuoteType('Thi công phần thô');
      } else {
        prefillQuoteType('Xây nhà trọn gói');
      }

      const formSection = document.getElementById('form-bao-gia');
      if (formSection) {
        formSection.scrollIntoView({ behavior: 'smooth' });
      }
      const nameInput = document.getElementById('q-name');
      if (nameInput) {
        setTimeout(() => nameInput.focus(), 500);
      }
    }

    /* ------------------------------------------------------------------------
       KHỞI TẠO TOÀN BỘ CHỨC NĂNG KHI TRANG TẢI XONG
       ------------------------------------------------------------------------ */
    document.addEventListener('DOMContentLoaded', function () {
      try {
        // Render dữ liệu trang chủ & tính dự toán mặc định
        renderConstructionProjects('all');
        renderDanangProjects();
        renderArticles();
        calculateEstimate();

        // Khởi tạo Hero Slider 2 banner tự trượt mỗi 3 giây
        showHeroSlide(0);
        startHeroAutoSlide();

        const prevBtn = document.getElementById('hero-prev');
        const nextBtn = document.getElementById('hero-next');
        const heroSlider = document.getElementById('hero-slider');

        if (prevBtn) {
          prevBtn.addEventListener('click', () => {
            showHeroSlide(currentSlide - 1);
            startHeroAutoSlide();
          });
        }
        if (nextBtn) {
          nextBtn.addEventListener('click', () => {
            showHeroSlide(currentSlide + 1);
            startHeroAutoSlide();
          });
        }

        document.querySelectorAll('.hero-dot').forEach(dot => {
          dot.addEventListener('click', () => {
            const idx = parseInt(dot.getAttribute('data-index') || '0', 10);
            showHeroSlide(idx);
            startHeroAutoSlide();
          });
        });

        // Hỗ trợ vuốt trái/phải banner trên điện thoại & tạm dừng khi di chuột trên máy tính
        if (heroSlider) {
          let touchStartX = 0;
          heroSlider.addEventListener('mouseenter', stopHeroAutoSlide);
          heroSlider.addEventListener('mouseleave', startHeroAutoSlide);
          heroSlider.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
            stopHeroAutoSlide();
          }, { passive: true });
          heroSlider.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
              showHeroSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
            }
            startHeroAutoSlide();
          }, { passive: true });
        }

        // Gắn sự kiện cho ô tìm kiếm nhanh trên Header
        const searchForm = document.getElementById('header-search-form');
        const searchInput = document.getElementById('header-search-input');
        if (searchInput) {
          searchInput.addEventListener('input', (e) => {
            performHeaderSearch(e.target.value);
          });
          searchInput.addEventListener('focus', (e) => {
            if (e.target.value.trim()) performHeaderSearch(e.target.value);
          });
        }
        if (searchForm && searchInput) {
          searchForm.addEventListener('submit', (e) => {
            e.preventDefault();
            performHeaderSearch(searchInput.value);
          });
        }
        document.addEventListener('click', (e) => {
          const formEl = document.getElementById('header-search-form');
          const resultsEl = document.getElementById('search-results-box');
          if (formEl && resultsEl && !formEl.contains(e.target) && !resultsEl.contains(e.target)) {
            hideHeaderSearch();
          }
        });

        // Xử lý gửi Form yêu cầu tư vấn & báo giá (dùng hộp thông báo nội tuyến, không dùng alert)
        const quoteForm = document.getElementById('quote-request-form');
        const feedbackEl = document.getElementById('quote-feedback');

        if (quoteForm) {
          quoteForm.addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const type = document.getElementById('q-type').value;

            if (!name || !phone) {
              feedbackEl.textContent = 'Vui lòng nhập đầy đủ họ tên và số điện thoại để GoHome liên hệ tư vấn.';
              feedbackEl.className = 'rounded-lg p-3 text-xs sm:text-sm font-medium bg-red-50 text-red-700 border border-red-200 block';
              return;
            }

            feedbackEl.innerHTML = '<i class="fa-solid fa-circle-check mr-1.5"></i>Cảm ơn <strong>' + name + '</strong>! Yêu cầu tư vấn hạng mục <strong>' + type + '</strong> đã được gửi thành công. Kiến trúc sư GoHome sẽ gọi lại qua số <strong>' + phone + '</strong> trong thời gian sớm nhất.';
            feedbackEl.className = 'rounded-lg p-3 text-xs sm:text-sm font-medium bg-emerald-50 text-emerald-800 border border-emerald-200 block';
            quoteForm.reset();
          });
        }

        // Hiện nút lên đầu trang khi cuộn
        const backTopBtn = document.getElementById('back-to-top-btn');
        window.addEventListener('scroll', () => {
          if (!backTopBtn) return;
          if (window.scrollY > 360) {
            backTopBtn.classList.remove('hidden');
            backTopBtn.classList.add('flex');
          } else {
            backTopBtn.classList.add('hidden');
            backTopBtn.classList.remove('flex');
          }
        }, { passive: true });

        // Đóng modal bằng phím ESC
        document.addEventListener('keydown', (e) => {
          if (e.key === 'Escape') {
            closeDetailModal();
            closeMobileMenu();
          }
        });
      } catch (err) {
        console.error('Lỗi khởi tạo trang GoHome:', err);
      }
    });
  </script>
</body>
</html>
