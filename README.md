<html lang="am">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ሰላም ዲዛይን | የባህልና ዘመናዊ አልባሳት</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Poppins', sans-serif; }
        h1, h2, h3 { font-family: 'Playfair Display', serif; }
    </style>
</head>
<body class="bg-stone-50">

    <!-- Header -->
    <nav class="bg-white py-6 shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-6 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <img src="logo.png" alt="Selam Logo" class="w-14 h-14 rounded-full border-2 border-amber-600 shadow-sm">
                <span class="text-3xl font-bold text-amber-950">ሰላም ዲዛይን</span>
            </div>
            <div class="hidden md:flex space-x-8 font-semibold text-stone-700">
                <a href="#" class="hover:text-amber-700">ዋና ገጽ</a>
                <a href="#about" class="hover:text-amber-700">ስለ እኛ</a>
                <a href="#shop" class="text-amber-700">አልባሳት</a>
                <a href="#footer" class="hover:text-amber-700">አድራሻ</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="bg-stone-950 text-white py-32 text-center relative overflow-hidden">
        <h1 class="text-5xl md:text-7xl mb-6">የጥበብና የፋሽን ውህደት</h1>
        <p class="text-stone-300 max-w-xl mx-auto mb-10 text-lg">የባህል ውበታችንን ከዘመናዊ ስፌት ጋር አዋህደን ለክብርዎ እናቀርባለን።</p>
        <a href="#shop" class="bg-amber-600 text-white px-12 py-4 rounded-full font-bold hover:bg-amber-700 transition">ስብስቦቻችንን ይመልከቱ</a>
    </header>

    <!-- ስለ እኛ (New Section) -->
    <section id="about" class="py-20 bg-white">
        <div class="container mx-auto px-6 text-center">
            <h2 class="text-3xl font-bold mb-8">ለምን ሰላም ዲዛይንን ይመርጣሉ?</h2>
            <div class="grid md:grid-cols-3 gap-12 text-stone-600">
                <div><h3 class="text-xl font-bold mb-2 text-amber-800">ጥራት ያለው ስፌት</h3><p>ከፍተኛ ክህሎት ባላቸው ባለሙያዎች የተሰፋ።</p></div>
                <div><h3 class="text-xl font-bold mb-2 text-amber-800">የዘመናዊነት እና የባህል ውህደት</h3><p>ለማንኛውም በዓል የሚሆኑ ልዩ ዲዛይኖች።</p></div>
                <div><h3 class="text-xl font-bold mb-2 text-amber-800">በወቅቱ ማድረስ</h3><p>ቃል በተገባው ጊዜ አልባሳትን እናደርሳለን።</p></div>
            </div>
        </div>
    </section>

    <!-- ምርቶች (Grid Section) -->
    <section id="shop" class="container mx-auto px-6 py-20">
        <h2 class="text-4xl font-bold mb-12 text-center text-stone-950">የቅርብ ጊዜ ስብስቦች</h2>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-8">
            <!-- ምርት 1 -->
            <div class="bg-white rounded-2xl shadow-lg hover:shadow-2xl transition duration-500 overflow-hidden">
                <img src="https://images.unsplash.com/photo-1595777457583-95e059d581b8?w=500" class="w-full h-80 object-cover">
                <div class="p-5">
                    <h3 class="text-2xl font-bold">የባህል ቀሚስ</h3>
                    <p class="text-amber-700 font-black text-xl mt-1">12,000 ETB</p>
                    <a href="https://wa.me/251911000000?text=ሰላም፣ የባህል ቀሚስ ማዘዝ እፈልጋለሁ።" target="_blank" class="block w-full mt-5 bg-stone-900 text-white text-center py-3 rounded-xl hover:bg-amber-700 transition font-bold">በዋትስአፕ እዘዝ</a>
                </div>
            </div>
            
            <!-- ተጨማሪ ምርቶችን እዚህ ማከል ትችያለሽ -->
            <div class="bg-white rounded-2xl shadow-lg hover:shadow-2xl transition duration-500 overflow-hidden">
                <img src="https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?w=500" class="w-full h-80 object-cover">
                <div class="p-5">
                    <h3 class="text-2xl font-bold">ዘመናዊ ቀሚስ</h3>
                    <p class="text-amber-700 font-black text-xl mt-1">8,500 ETB</p>
                    <a href="https://wa.me/251911000000?text=ሰላም፣ ዘመናዊ ቀሚስ ማዘዝ እፈልጋለሁ።" target="_blank" class="block w-full mt-5 bg-stone-900 text-white text-center py-3 rounded-xl hover:bg-amber-700 transition font-bold">በዋትስአፕ እዘዝ</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="footer" class="bg-stone-900 text-white py-12 text-center">
        <div class="mb-6">
            <h4 class="text-2xl font-bold mb-2">ያግኙን</h4>
            <p>ስልክ፡ +251 911 00 00 00</p>
            <p>አድራሻ፡ አዲስ አበባ፣ ኢትዮጵያ</p>
        </div>
        <p>&copy; 2026 ሰላም ዲዛይን - የፋሽን ጥበብ ማዕከል</p>
    </footer>

</body>
</html>
