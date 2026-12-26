mkdir -p app/Http/Controllers resources/views/{layouts,pages,courses,errors}

cat << 'EOF' > routes/web.php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\PageController;
use App\Http\Controllers\CourseController;

Route::controller(PageController::class)->group(function () {
    Route::get('/', 'home')->name('home');
    Route::get('/about', 'about')->name('about');
    Route::get('/contact', 'contact')->name('contact');
});

Route::view('/faq', 'pages.faq')->name('faq');

Route::get('/courses/category/{name}', [CourseController::class, 'category'])
    ->whereIn('name', ['web', 'design'])
    ->name('courses.category');

Route::resource('courses', CourseController::class)->only(['index', 'show']);

Route::fallback(function () {
    return response()->view('errors.404', [], 404);
});
EOF

cat << 'EOF' > app/Http/Controllers/PageController.php
<?php

namespace App\Http\Controllers;

class PageController extends Controller
{
    public function home()    { return view('pages.home'); }
    public function about()   { return view('pages.about'); }
    public function contact() { return view('pages.contact'); }
}
EOF

cat << 'EOF' > app/Http/Controllers/CourseController.php
<?php

namespace App\Http\Controllers;

class CourseController extends Controller
{
    private function getCourses(): array
    {
        return [
            ['id' => 1, 'title' => 'تطوير الويب باستخدام Laravel', 'instructor' => 'أحمد الخطيب', 'category' => 'web', 'price' => 45],
            ['id' => 2, 'title' => 'أساسيات HTML و CSS', 'instructor' => 'سارة محمود', 'category' => 'web', 'price' => 20],
            ['id' => 3, 'title' => 'تصميم واجهات المستخدم UI/UX', 'instructor' => 'ليلى حسن', 'category' => 'design', 'price' => 65],
            ['id' => 4, 'title' => 'برمجة PHP للمبتدئين', 'instructor' => 'محمد سالم', 'category' => 'web', 'price' => 35],
            ['id' => 5, 'title' => 'تصميم الجرافيك باستخدام Photoshop', 'instructor' => 'رنا خالد', 'category' => 'design', 'price' => 55],
            ['id' => 6, 'title' => 'أساسيات JavaScript الحديثة', 'instructor' => 'خالد ناصر', 'category' => 'web', 'price' => 70],
        ];
    }

    public function index()
    {
        $courses = $this->getCourses();
        return view('courses.index', compact('courses'));
    }

    public function show(string $id)
    {
        foreach ($this->getCourses() as $course) {
            if ($course['id'] == $id) {
                return view('courses.show', compact('course'));
            }
        }
        abort(404);
    }

    public function category(string $name)
    {
        $courses = array_filter($this->getCourses(), fn($c) => $c['category'] === $name);
        return view('courses.index', compact('courses'));
    }
}
EOF

cat << 'EOF' > resources/views/layouts/app.blade.php
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>@yield('title', 'منصة مسار')</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.rtl.min.css">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

    <nav class="navbar navbar-expand navbar-dark bg-primary px-3">
        <a class="navbar-brand fw-bold" href="{{ route('home') }}">منصة مسار</a>
        <div class="navbar-nav">
            <a @class(['nav-link', 'active fw-bold' => request()->routeIs('home')]) href="{{ route('home') }}">الرئيسية</a>
            <a @class(['nav-link', 'active fw-bold' => request()->routeIs('courses.*')]) href="{{ route('courses.index') }}">الدورات</a>
            <a @class(['nav-link', 'active fw-bold' => request()->routeIs('about')]) href="{{ route('about') }}">من نحن</a>
            <a @class(['nav-link', 'active fw-bold' => request()->routeIs('contact')]) href="{{ route('contact') }}">تواصل معنا</a>
            <a @class(['nav-link', 'active fw-bold' => request()->routeIs('faq')]) href="{{ route('faq') }}">الأسئلة</a>
        </div>
    </nav>

    <main class="container my-4 flex-grow-1">
        @yield('content')
    </main>

    <footer class="bg-dark text-white text-center py-3">
        جميع الحقوق محفوظة &copy; {{ date('Y') }} منصة مسار - إعداد: عمر ابراهيم
    </footer>

</body>
</html>
EOF

cat << 'EOF' > resources/views/pages/home.blade.php
@extends('layouts.app')
@section('title', 'الرئيسية - منصة مسار')
@section('content')
    <div class="p-5 bg-white rounded shadow-sm text-center">
        <h1 class="text-primary">مرحباً بك في منصة مسار</h1>
        <p class="text-muted">دورات عملية مبسّطة لتعلم البرمجة والتصميم بأسعار مناسبة.</p>
        <a href="{{ route('courses.index') }}" class="btn btn-primary">تصفح الدورات</a>
    </div>
@endsection
EOF

cat << 'EOF' > resources/views/pages/about.blade.php
@extends('layouts.app')
@section('title', 'من نحن - منصة مسار')
@section('content')
    <h2>من نحن</h2>
    <p>منصة تعليمية مصغّرة مبنية بإطار Laravel لعرض الدورات التدريبية بدون قاعدة بيانات.</p>
    <p><strong>إعداد الطالب:</strong> عمر ابراهيم</p>
@endsection
EOF

cat << 'EOF' > resources/views/pages/contact.blade.php
@extends('layouts.app')
@section('title', 'تواصل معنا - منصة مسار')
@section('content')
    <div class="card p-4 shadow-sm">
        <h2 class="text-primary mb-3">تواصل معنا</h2>
        <p><strong>الاسم:</strong> عمر ابراهيم</p>
        <p><strong>البريد الإلكتروني:</strong> omarirahim@gamil.com</p>
        <p><strong>رقم الهاتف:</strong> 12347899323</p>
    </div>
@endsection
EOF

cat << 'EOF' > resources/views/pages/faq.blade.php
@extends('layouts.app')
@section('title', 'الأسئلة الشائعة - منصة مسار')
@section('content')
    <h2>الأسئلة الشائعة</h2>
    <p><strong>هل الدورات مناسبة للمبتدئين؟</strong> نعم، تبدأ من الصفر.</p>
    <p><strong>كم أسعار الدورات؟</strong> تتراوح الأسعار بين 20$ و 70$.</p>
@endsection
EOF

cat << 'EOF' > resources/views/courses/index.blade.php
@extends('layouts.app')
@section('title', 'قائمة الدورات - منصة مسار')
@section('content')
    <div class="d-flex justify-content-between align-items-center mb-3">
        <h2>الدورات</h2>
        <div>
            <a href="{{ route('courses.index') }}" class="btn btn-sm btn-outline-primary">الكل</a>
            <a href="{{ route('courses.category', 'web') }}" class="btn btn-sm btn-outline-primary">ويب</a>
            <a href="{{ route('courses.category', 'design') }}" class="btn btn-sm btn-outline-primary">تصميم</a>
        </div>
    </div>

    <div class="row g-3">
        @forelse ($courses as $course)
            <div class="col-md-4">
                <div @class(['card h-100', 'border-primary border-2' => $loop->first])>
                    <div class="card-body">
                        <span class="badge bg-dark">#{{ $loop->iteration }}</span>
                        @if ($loop->first) <span class="badge bg-primary">الأولى</span> @endif
                        @if ($course['price'] < 50) <span class="badge bg-success">عرض خاص</span> @endif

                        <h5 class="mt-2">{{ $course['title'] }}</h5>
                        <p class="mb-1">المدرب: {{ $course['instructor'] }}</p>
                        <p class="fw-bold text-success">{{ $course['price'] }}$</p>
                        <a href="{{ route('courses.show', $course['id']) }}" class="btn btn-primary btn-sm">التفاصيل</a>
                    </div>
                </div>
            </div>
        @empty
            <div class="alert alert-warning text-center">لا يوجد عناصر حالياً</div>
        @endforelse
    </div>
@endsection
EOF

cat << 'EOF' > resources/views/courses/show.blade.php
@extends('layouts.app')
@section('title', $course['title'])
@section('content')
    <div class="card p-4 shadow-sm">
        <h2>{{ $course['title'] }}</h2>
        <p><strong>الرقم:</strong> {{ $course['id'] }}</p>
        <p><strong>المدرب:</strong> {{ $course['instructor'] }}</p>
        <p><strong>التصنيف:</strong> {{ $course['category'] }}</p>
        <p><strong>السعر:</strong> {{ $course['price'] }}$</p>
        <a href="{{ route('courses.index') }}" class="btn btn-secondary">رجوع إلى القائمة</a>
    </div>
@endsection
EOF

cat << 'EOF' > resources/views/errors/404.blade.php
@extends('layouts.app')
@section('title', '404')
@section('content')
    <div class="text-center py-5">
        <h1 class="display-3 text-danger">404</h1>
        <p class="fs-4">الصفحة غير موجودة</p>
        <a href="{{ route('home') }}" class="btn btn-primary">العودة للرئيسية</a>
    </div>
@endsection
EOF

php artisan route:list --except-vendor
