# Supabase_SQL

## TAB 1: Extensions
```
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```


##  TAB 2: Tables

```
-- ============================================================
-- ✅ شغّله تاني بعد الـ Extensions
-- ترتيب الإنشاء مهم جداً بسبب الـ Foreign Keys
-- ============================================================


-- ─────────────────────────────────────────────────────────────
-- 1. branches  (لازم يتعمل قبل orders)
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS branches (
  id         SERIAL PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  address    TEXT NOT NULL,
  phone      VARCHAR(20),
  is_active  BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 2. customers  (لازم يتعمل قبل orders و loyalty_transactions)
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS customers (
  id             UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  chat_id        VARCHAR(50) UNIQUE NOT NULL,   -- رقم تليجرام
  name           VARCHAR(255),
  phone          VARCHAR(20),
  loyalty_points INTEGER DEFAULT 0,
  loyalty_tier   VARCHAR(20) DEFAULT 'bronze'   -- bronze / silver / gold / platinum
                   CHECK (loyalty_tier IN ('bronze','silver','gold','platinum')),
  total_spent    DECIMAL(10,2) DEFAULT 0.00,
  orders_count   INTEGER DEFAULT 0,
  created_at     TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 3. products  (المنيو)
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS products (
  id               SERIAL PRIMARY KEY,
  name             VARCHAR(255) NOT NULL,
  description      TEXT,
  category         VARCHAR(100),
  price            DECIMAL(10,2) NOT NULL,
  calories         INTEGER,
  is_available     BOOLEAN DEFAULT TRUE,
  stock_quantity   INTEGER DEFAULT NULL,
  allergens        TEXT,
  preparation_time INTEGER,
  created_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 4. orders
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS orders (
  id               SERIAL PRIMARY KEY,
  custom_id        VARCHAR(50) UNIQUE,           -- الرقم المرئي للعميل
  customer_name    VARCHAR(255),
  customer_phone   VARCHAR(20),
  total_amount     DECIMAL(10,2),
  status           VARCHAR(50) DEFAULT 'Pending'
                     CHECK (status IN ('Pending','Preparing','Completed','Cancelled')),
  order_type       VARCHAR(50)
                     CHECK (order_type IN ('توصيل','تيك أواي','صالة')),
  payment_method   VARCHAR(50)
                     CHECK (payment_method IN ('cash','visa','vodafone_cash','instapay','app')),
  delivery_address TEXT,
  delivery_fee     DECIMAL(10,2) DEFAULT 0.00,
  discount_amount  DECIMAL(10,2) DEFAULT 0.00,
  promo_code       VARCHAR(50),
  notes            TEXT,
  branch_id        INTEGER REFERENCES branches(id),
  created_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 5. order_items  (تفاصيل كل أوردر — أهم جدول)
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS order_items (
  id             SERIAL PRIMARY KEY,
  order_id       INTEGER REFERENCES orders(id) ON DELETE CASCADE,
  product_id     INTEGER REFERENCES products(id),
  quantity       INTEGER NOT NULL CHECK (quantity > 0),
  price_at_time  DECIMAL(10,2) NOT NULL,   -- السعر وقت الطلب يُحفظ هنا
  notes          TEXT
);


-- ─────────────────────────────────────────────────────────────
-- 6. conversations  (سجل محادثات البوت)
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS conversations (
  id               SERIAL PRIMARY KEY,
  telegram_chat_id VARCHAR(50) NOT NULL,
  customer_name    VARCHAR(255),
  last_message     TEXT,
  sentiment        VARCHAR(50),   -- Positive / Negative / Neutral
  escalated        BOOLEAN DEFAULT FALSE,
  resolved_at      TIMESTAMP,
  created_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 7. daily_reports
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS daily_reports (
  id                  SERIAL PRIMARY KEY,
  report_date         DATE UNIQUE NOT NULL DEFAULT CURRENT_DATE,
  orders_confirmed    INTEGER DEFAULT 0,
  orders_pending      INTEGER DEFAULT 0,
  orders_cancelled    INTEGER DEFAULT 0,
  sentiment_positive  INTEGER DEFAULT 0,
  sentiment_neutral   INTEGER DEFAULT 0,
  sentiment_negative  INTEGER DEFAULT 0,
  errors_total        INTEGER DEFAULT 0,
  errors_list         TEXT,
  created_at          TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 8. notifications
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS notifications (
  id         SERIAL PRIMARY KEY,
  title      VARCHAR(255) NOT NULL,
  message    TEXT NOT NULL,
  type       VARCHAR(50),   -- 'New Order' / 'Stock Alert'
  is_read    BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 9. weekly_offers  (العروض الأسبوعية)
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS weekly_offers (
  id             SERIAL PRIMARY KEY,
  day_of_week    INTEGER NOT NULL CHECK (day_of_week BETWEEN 0 AND 6),  -- 0=أحد ... 6=سبت
  day_name       TEXT NOT NULL,
  title          TEXT NOT NULL,
  description    TEXT NOT NULL,
  discount_type  TEXT CHECK (discount_type IN ('percentage','fixed','free_item','bogo')),
  discount_value DECIMAL(10,2),
  applies_to     TEXT,
  is_active      BOOLEAN DEFAULT TRUE,
  created_at     TIMESTAMP DEFAULT NOW()
);


-- ─────────────────────────────────────────────────────────────
-- 10. loyalty_transactions
-- ─────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS loyalty_transactions (
  id              SERIAL PRIMARY KEY,
  customer_id     UUID REFERENCES customers(id) ON DELETE CASCADE,
  order_id        INTEGER REFERENCES orders(id) ON DELETE SET NULL,
  points_earned   INTEGER DEFAULT 0,
  points_redeemed INTEGER DEFAULT 0,
  balance_after   INTEGER NOT NULL,
  reason          TEXT,
  created_at      TIMESTAMP DEFAULT NOW()
);

```



## Data 

```
-- ============================================================
-- TAB 3: Seed Data  (البيانات الأولية)
-- ✅ شغّله بعد الـ Tables
-- ============================================================


-- ─────────────────────────────────────────────────────────────
-- الفروع (7 فروع)
-- ─────────────────────────────────────────────────────────────
INSERT INTO branches (name, address, phone) VALUES
('فرع الزمالك (الرئيسي)',  'شارع 26 يوليو، الزمالك، القاهرة',                    '01001234567'),
('فرع مدينة نصر',          'شارع مكرم عبيد، مدينة نصر',                          '01001234568'),
('فرع التجمع الخامس',      'شارع التسعين، التجمع الخامس',                        '01001234569'),
('فرع المهندسين',          '47 شارع جامعة الدول العربية، المهندسين، الجيزة',     '02-33456789'),
('فرع مصر الجديدة',        '15 شارع الحجاز، مصر الجديدة، القاهرة',              '02-24234567'),
('فرع الهرم',              'شارع الهرم، بالقرب من البوابة الرئيسية، الجيزة',     '02-35671234'),
('فرع الشروق',             'المنطقة التجارية، مدينة الشروق، القاهرة',            '02-26543210')
ON CONFLICT DO NOTHING;


-- ─────────────────────────────────────────────────────────────
-- المنتجات
-- ─────────────────────────────────────────────────────────────
INSERT INTO products (name, description, category, price, calories, is_available) VALUES

-- المشروبات الساخنة
('شاي أحمر مصري',        'شاي كرك بالنعناع أو بالياسمين حسب الطلب',              'المشروبات الساخنة', 25.00, 10,  true),
('شاي أخضر',             'شاي أخضر صيني مع ليمون أو نعناع',                      'المشروبات الساخنة', 30.00, 5,   true),
('شاي أعشاب',            'خلطة أعشاب طبيعية: بابونج وزعتر وريحان',               'المشروبات الساخنة', 35.00, 8,   true),
('قهوة تركية',           'قهوة عربية تركية مع الهيل — سادة أو وسط أو زيادة',    'المشروبات الساخنة', 35.00, 15,  true),
('قهوة فرنسية (اسبريسو)','اسبريسو مزدوج محضر بأجود حبوب البن المختارة',          'المشروبات الساخنة', 45.00, 10,  true),
('لاتيه',                'اسبريسو مع حليب مبخر كريمي بالفانيليا أو الكراميل',    'المشروبات الساخنة', 55.00, 180, true),
('كابتشينو',             'اسبريسو مع رغوة الحليب ورشة قرفة',                     'المشروبات الساخنة', 55.00, 150, true),
('موكا',                 'اسبريسو مع شوكولاتة وحليب مبخر',                       'المشروبات الساخنة', 60.00, 200, true),
('قهوة عربية بالزعفران', 'قهوة عربية أصيلة بالزعفران والهيل',                    'المشروبات الساخنة', 45.00, 20,  true),
('نسكافيه',              'نسكافيه سريع التحضير مع حليب أو سادة',                 'المشروبات الساخنة', 30.00, 30,  true),
('شاي بالحليب',          'شاي أسود كامل مع الحليب الطازج',                       'المشروبات الساخنة', 30.00, 80,  true),
('كوكاو ساخن',           'مشروب الكاكاو بالحليب الكامل والكريمة',                'المشروبات الساخنة', 50.00, 250, true),

-- العصائر الطازجة
('عصير برتقال',          'برتقال طازج معصور لحظياً',                             'العصائر الطازجة',  40.00, 110, true),
('عصير مانجو',           'مانجو مصرية أصيلة موسمية',                             'العصائر الطازجة',  45.00, 130, true),
('عصير جوافة',           'جوافة بلدي طازجة',                                     'العصائر الطازجة',  40.00, 100, true),
('عصير قصب',             'قصب طازج مع ليمون ونعناع',                             'العصائر الطازجة',  35.00, 120, true),
('عصير رمان',            'رمان مصري معصور طازج',                                 'العصائر الطازجة',  55.00, 95,  true),
('عصير تفاح',            'تفاح أخضر طازج',                                       'العصائر الطازجة',  45.00, 115, true),
('عصير فراولة',          'فراولة طازجة مع ليمون',                                'العصائر الطازجة',  50.00, 90,  true),
('عصير أناناس',          'أناناس طازج معصور',                                    'العصائر الطازجة',  50.00, 80,  true),
('عصير خوخ',             'خوخ موسمي طازج',                                       'العصائر الطازجة',  45.00, 100, true),
('عصير مانجو وبرتقال',   'خلطة من المانجو والبرتقال الطازج',                     'العصائر الطازجة',  55.00, 140, true),
('عصير جزر وبرتقال',     'جزر طازج مع برتقال وزنجبيل',                          'العصائر الطازجة',  50.00, 90,  true),

-- الموكتيلات
('موهيتو نعناع',         'نعناع طازج مع ليمون وسكر وماء غازي',                  'الموكتيلات',       65.00, 120, true),
('بلو لاجون',            'ليمون وعرق سوس وصودا وسيروب التوت الأزرق',            'الموكتيلات',       70.00, 130, true),
('باشن فروت كولادا',     'عصير الباشن فروت مع حليب جوز الهند',                  'الموكتيلات',       75.00, 200, true),
('لايم ميلك شيك',        'ليمون مع حليب وسكر وثلج مجروش',                       'الموكتيلات',       65.00, 280, true),
('ستراوبيري موكتيل',     'فراولة طازجة مع ليمون وصودا وسيروب',                  'الموكتيلات',       70.00, 150, true),
('تروبيكال سنسيشن',      'مانجو وأناناس وجوز الهند بدون كحول',                  'الموكتيلات',       75.00, 180, true),
('روز ليمونيد',          'ليمون مع ماء الورد والنعناع',                          'الموكتيلات',       60.00, 100, true),
('سنست برتقال',          'برتقال وجزر وزنجبيل ومانجو',                          'الموكتيلات',       70.00, 160, true),

-- السموثي والشيك
('سموثي الطاقة',         'موز وعسل وشوفان وحليب',                               'السموثي والشيك',   75.00, 350, true),
('سموثي المانجو',        'مانجو وموز وحليب جوز الهند',                           'السموثي والشيك',   70.00, 300, true),
('سموثي الفراولة',       'فراولة وموز ولبن',                                     'السموثي والشيك',   70.00, 270, true),
('سموثي الأفوكادو',      'أفوكادو وعسل وحليب اللوز',                            'السموثي والشيك',   80.00, 320, true),
('سموثي التوت',          'توت أسود وأحمر مجمد مع لبن',                          'السموثي والشيك',   75.00, 240, true),
('شيك الشوكولاتة',       'آيس كريم شوكولاتة مع حليب وقشطة',                    'السموثي والشيك',   80.00, 450, true),
('شيك الفانيليا',        'آيس كريم فانيليا مع حليب',                            'السموثي والشيك',   75.00, 400, true),
('شيك الكراميل',         'كراميل مع آيس كريم وحليب وكريمة',                     'السموثي والشيك',   85.00, 480, true),

-- المياه والغازيات
('مياه معدنية صغيرة 330 مل',      'برق أو سيوا أو دومتي',                       'المياه والغازيات', 15.00, 0,   true),
('مياه معدنية كبيرة 600 مل',      'برق أو سيوا',                                'المياه والغازيات', 20.00, 0,   true),
('مياه فوارة',                    'مياه غازية طبيعية',                           'المياه والغازيات', 25.00, 0,   true),
('مشروبات غازية علبة 330 مل',     'بيبسي أو سفن أب أو ميريندا أو فانتا',        'المياه والغازيات', 20.00, 140, true),
('مشروبات غازية زجاجة 600 مل',    'كولا أو فانتا أو بيبسي',                     'المياه والغازيات', 25.00, 200, true),
('سودا بالليمون',                 'ماء غازي مع عصير ليمون طازج',                'المياه والغازيات', 30.00, 40,  true),

-- الشوربات
('شوربة العدس',          'عدس أحمر مع كمون وعصير ليمون',                        'الشوربات',         45.00, 200, true),
('شوربة الخضار',         'خضار طازجة موسمية مع مرق الدجاج',                     'الشوربات',         50.00, 150, true),
('شوربة الفطر الكريمي',  'فطر طازج مع قشطة وثوم محمر',                         'الشوربات',         60.00, 280, true),
('شوربة البصل الفرنسي',  'بصل محمر ببطء مع مرق اللحم وخبز البريوش',            'الشوربات',         65.00, 300, true),
('شوربة الدجاج بالشعيرية','مرق دجاج شفاف مع شعيرية وخضار',                     'الشوربات',         55.00, 180, true),
('شوربة البطاطس والكراث','بيريه البطاطس مع الكراث والقشطة',                     'الشوربات',         60.00, 250, true),

-- المقبلات والسلطات
('حمص بالطحينة',         'حمص ناعم مع طحينة وزيت زيتون وكمون',                 'المقبلات',         45.00, 310, true),
('بابا غنوج',            'باذنجان مشوي مع طحينة وليمون وثوم',                  'المقبلات',         45.00, 200, true),
('فتوش شامي',            'خس وطماطم وفجل وخبز مقرمش مع تتبيلة الرمان',         'المقبلات',         55.00, 180, true),
('فلافل مصري (طعمية)',   'طعمية بلدية مقلية طازجة مع صلصة الطحينة',             'المقبلات',         40.00, 300, true),
('متبل',                 'باذنجان بالزبادي والثوم',                             'المقبلات',         40.00, 150, true),
('سلطة يونانية',         'خيار وطماطم وزيتون وجبن فيتا وزيت زيتون',            'المقبلات',         65.00, 250, true),
('سلطة قيصر',            'خس روماني وكروتون وصلصة القيصر وجبن البارميزان',      'المقبلات',         70.00, 320, true),
('سلطة خضار مشكل',       'خضار طازجة موسمية مع تتبيلة خل بلسمي',               'المقبلات',         50.00, 120, true),
('ورق عنب',              'ورق عنب محشو بالأرز والبقدونس والطماطم',              'المقبلات',         65.00, 280, true),
('كبة مقلية',            'كبة برغل محشوة لحم مفروم ومكسرات',                   'المقبلات',         70.00, 380, true),
('سمبوسة دجاج',          'مثلثات عجين هشة محشوة بالدجاج والجبن',               'المقبلات',         65.00, 350, true),
('جبن قريش بالعسل',      'جبن قريش مصري مع عسل بلدي وزعتر',                    'المقبلات',         55.00, 220, true),

-- المشاوي
('كفتة مشوية',           'لحم مفروم مع البصل والبقدونس والبهارات المشكلة',       'المشاوي',          120.00, 420,  true),
('كباب حلبي',            'كباب لحم بهارات الشام مع صنوبر',                      'المشاوي',          140.00, 450,  true),
('شيش طاووق',            'مكعبات صدر دجاج متبلة بالثوم والزعفران والليمون',     'المشاوي',          130.00, 380,  true),
('ريش ضاني مشوية',       'ريش خروف مارينيت بالأعشاب مشوية على الفحم',           'المشاوي',          180.00, 580,  true),
('مشاوي مشكلة عائلية',   'تشكيلة ضخمة لأربعة أشخاص مع جميع الإضافات',          'المشاوي',          700.00, 3200, true),

-- المأكولات البحرية
('سمك فيليه مشوي',       'فيليه بلطي أو دنيس مع أعشاب وزبدة الليمون',           'المأكولات البحرية', 160.00, 320, true),
('جمبري مشوي',           'جمبري كبير مع ثوم وزبدة وبقدونس',                    'المأكولات البحرية', 200.00, 350, true),
('مكرونة الجمبري',       'فيتوتشيني بالجمبري وصلصة القشطة',                    'المأكولات البحرية', 175.00, 600, true),

-- أطباق الدجاج والأرز
('دجاج مشوي بالأعشاب',   'صدر دجاج مع روزماري وثوم وليمون',                    'أطباق الدجاج',      130.00, 350, true),
('أرز بسمتي بالزعفران',  'أرز بسمتي مطهو مع الزعفران والمكسرات',               'أطباق الأرز',       60.00,  400, true),
('محاشي مشكلة',          'تشكيلة من كوسة وطماطم وفلفل وباذنجان',               'المحاشي',           160.00, 600, true),

-- البيتزا
('بيتزا مارجريتا',       'طماطم وجبن موزاريلا وريحان طازج (حجم كبير)',           'البيتزا',           150.00, NULL, true),
('بيتزا دجاج وفطر',      'دجاج مشوي وفطر وصلصة الكريمة (حجم كبير)',             'البيتزا',           195.00, NULL, true),
('بيتزا شاورما',         'دجاج شاورما وبصل وصلصة الثوم (حجم كبير)',             'البيتزا',           200.00, NULL, true),

-- السندويشات والإضافات
('برجر لحم كلاسيك',      'برجر بقري 180 جرام مع جبن وخس وطماطم',               'السندويشات',        95.00,  650,  true),
('شاورما دجاج سندويتش',  'دجاج شاورما مع صلصة الثوم والخضار في خبز',           'السندويشات',        70.00,  480,  true),
('بطاطس مقلية',          'بطاطس ذهبية مقرمشة — 200 جرام',                      'الإضافات',          35.00,  NULL, true),

-- الحلويات
('أم علي',               'حلوى مصرية أصيلة بالعجين والمكسرات والقشطة',          'الحلويات',          65.00, 500, true),
('كنافة بالقشطة',        'كنافة ناعمة بالقشطة الطازجة والقطر',                 'الحلويات',          70.00, 550, true),
('تشيز كيك',             'تشيز كيك كريمي بالفراولة أو التوت',                  'الحلويات',          75.00, 450, true)

ON CONFLICT DO NOTHING;


-- ─────────────────────────────────────────────────────────────
-- كميات مخزون لبعض الأصناف
-- ─────────────────────────────────────────────────────────────
UPDATE products SET stock_quantity = 50 WHERE name = 'عصير برتقال';
UPDATE products SET stock_quantity = 30 WHERE name = 'عصير مانجو';
UPDATE products SET stock_quantity = 15 WHERE name = 'تشيز كيك';
UPDATE products SET stock_quantity = 20 WHERE name = 'أم علي';


-- ─────────────────────────────────────────────────────────────
-- العروض الأسبوعية
-- ─────────────────────────────────────────────────────────────
INSERT INTO weekly_offers (day_of_week, day_name, title, description, discount_type, discount_value, applies_to) VALUES
(6, 'السبت',    'يوم الفطار',    'خصم 20٪ على وجبات الإفطار من 10 ص حتى 12 ظهراً',      'percentage', 20.00,  'وجبات الإفطار'),
(0, 'الأحد',   'عيلتنا',        'وجبة الأسرة الكبيرة بسعر 600 جنيه بدلاً من 700 جنيه', 'fixed',      100.00, 'مشاوي مشكلة عائلية'),
(1, 'الاثنين', 'يوم الباستا',   'اشترِ وجبة باستا واحصل على الثانية بنصف السعر',        'bogo',       50.00,  'الباستا'),
(2, 'الثلاثاء','يوم الشاي',     'شاي أو قهوة مجانية مع أي وجبة رئيسية',               'free_item',  0.00,   'المشروبات الساخنة'),
(3, 'الأربعاء','يوم الأطفال',   'وجبة أطفال مجانية مع كل وجبتين رئيسيتين',            'free_item',  0.00,   'وجبات الأطفال'),
(4, 'الخميس',  'ليلة المشاوي',  'خصم 15٪ على جميع أصناف المشاوي',                     'percentage', 15.00,  'المشاوي'),
(5, 'الجمعة',  'يوم البركة',    'بوفيه جمعة شامل بسعر 180 جنيه للفرد',               'fixed',      180.00, 'بوفيه الجمعة')
ON CONFLICT DO NOTHING;


-- ─────────────────────────────────────────────────────────────
-- إشعارات أولية
-- ─────────────────────────────────────────────────────────────
INSERT INTO notifications (title, message, type) VALUES
('طلب جديد!',    'تم استلام طلب جديد بقيمة 350 جنيه لفرع الزمالك', 'New Order'),
('تنبيه مخزون', 'عصير البرتقال أوشك على النفاذ من المخزن',          'Stock Alert')
ON CONFLICT DO NOTHING;

```



## Functions

```
-- ============================================================
-- TAB 4: Functions
-- ✅ شغّله بعد الـ Tables
-- ============================================================


-- ─────────────────────────────────────────────────────────────
-- 1. search_products_smart
--    البحث عن منتج بالاسم مع دعم البحث الغامض (trigram)
-- ─────────────────────────────────────────────────────────────
CREATE OR REPLACE FUNCTION search_products_smart(search_text TEXT)
RETURNS TABLE (
  id         INT,
  name       VARCHAR(255),
  price      DECIMAL,
  category   VARCHAR(100),
  similarity REAL
)
SECURITY DEFINER
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN QUERY
  SELECT
    p.id,
    p.name,
    p.price,
    p.category,
    similarity(p.name::TEXT, search_text) AS similarity
  FROM products p
  WHERE
    p.is_available = true
    AND (
      p.name ILIKE '%' || search_text || '%'
      OR similarity(p.name::TEXT, search_text) > 0.3
    )
  ORDER BY similarity DESC
  LIMIT 5;
END;
$$;


-- ─────────────────────────────────────────────────────────────
-- 2. place_complete_order
--    تحفظ أوردر كامل (رأس + تفاصيل) في خطوة واحدة
--    وتحسب الـ total تلقائياً
-- ─────────────────────────────────────────────────────────────
CREATE OR REPLACE FUNCTION place_complete_order(
  p_custom_id        VARCHAR(50),
  p_customer_name    VARCHAR(255),
  p_customer_phone   VARCHAR(20),
  p_delivery_address TEXT,
  p_payment_method   VARCHAR(50),
  p_order_type       VARCHAR(50),
  p_branch_id        INT,
  p_items            JSONB   -- [{product_id, quantity, price_at_time}]
)
RETURNS VARCHAR
SECURITY DEFINER
LANGUAGE plpgsql
AS $$
DECLARE
  v_order_id INT;
  v_item     RECORD;
  v_total    DECIMAL := 0;
BEGIN
  -- احسب الـ total من الأصناف
  FOR v_item IN
    SELECT * FROM jsonb_to_recordset(p_items)
    AS x(product_id INT, quantity INTEGER, price_at_time DECIMAL)
  LOOP
    v_total := v_total + (v_item.price_at_time * v_item.quantity);
  END LOOP;

  -- أدخل رأس الأوردر
  INSERT INTO orders (
    custom_id, customer_name, customer_phone,
    delivery_address, payment_method, order_type,
    branch_id, total_amount, status
  )
  VALUES (
    p_custom_id, p_customer_name, p_customer_phone,
    p_delivery_address, p_payment_method, p_order_type,
    p_branch_id, v_total, 'Pending'
  )
  RETURNING id INTO v_order_id;

  -- أدخل تفاصيل الأصناف
  FOR v_item IN
    SELECT * FROM jsonb_to_recordset(p_items)
    AS x(product_id INT, quantity INTEGER, price_at_time DECIMAL)
  LOOP
    INSERT INTO order_items (order_id, product_id, quantity, price_at_time)
    VALUES (v_order_id, v_item.product_id, v_item.quantity, v_item.price_at_time);
  END LOOP;

  RETURN p_custom_id;
END;
$$;


-- ─────────────────────────────────────────────────────────────
-- 3. get_order_details
--    تجيب تفاصيل أوردر كامل بالـ custom_id
-- ─────────────────────────────────────────────────────────────
CREATE OR REPLACE FUNCTION get_order_details(p_order_id VARCHAR(50))
RETURNS TABLE (
  order_id     VARCHAR(50),
  status       VARCHAR(50),
  total_amount DECIMAL,
  created_at   TIMESTAMPTZ,
  items        JSONB
)
SECURITY DEFINER
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN QUERY
  SELECT
    o.custom_id,
    o.status,
    o.total_amount,
    o.created_at,
    jsonb_agg(jsonb_build_object(
      'product_name', p.name,
      'quantity',     oi.quantity,
      'price',        oi.price_at_time
    )) AS items
  FROM orders o
  JOIN order_items oi ON o.id = oi.order_id
  JOIN products p     ON oi.product_id = p.id
  WHERE o.custom_id = p_order_id
  GROUP BY o.custom_id, o.status, o.total_amount, o.created_at;
END;
$$;


-- ─────────────────────────────────────────────────────────────
-- 4. cancel_order_smart
--    تلغي أوردر بذكاء مع رسائل واضحة بالعربي
-- ─────────────────────────────────────────────────────────────
CREATE OR REPLACE FUNCTION cancel_order_smart(p_order_id VARCHAR(50))
RETURNS TEXT
SECURITY DEFINER
LANGUAGE plpgsql
AS $$
DECLARE
  v_status VARCHAR(50);
BEGIN
  SELECT status INTO v_status
  FROM orders WHERE custom_id = p_order_id;

  IF v_status IS NULL THEN
    RETURN 'الأوردر ده مش موجود.';
  ELSIF v_status = 'Cancelled' THEN
    RETURN 'الأوردر ملغي بالفعل.';
  ELSIF v_status IN ('Preparing', 'Completed') THEN
    RETURN 'للأسف مش هينفع نلغي لأنه بدأ يتحضر.';
  ELSE
    UPDATE orders SET status = 'Cancelled'
    WHERE custom_id = p_order_id;
    RETURN 'تم إلغاء الأوردر بنجاح.';
  END IF;
END;
$$;


-- ─────────────────────────────────────────────────────────────
-- 5. update_customer_loyalty
--    تحدّث نقاط الولاء والـ tier تلقائياً (تُستدعى من الـ Trigger)
-- ─────────────────────────────────────────────────────────────
CREATE OR REPLACE FUNCTION update_customer_loyalty()
RETURNS TRIGGER
SECURITY DEFINER
LANGUAGE plpgsql
AS $$
BEGIN
  UPDATE customers
  SET
    loyalty_points = loyalty_points + FLOOR(NEW.total_amount),
    total_spent    = total_spent    + NEW.total_amount,
    orders_count   = orders_count   + 1,
    loyalty_tier   = CASE
      WHEN loyalty_points + FLOOR(NEW.total_amount) >= 10000 THEN 'platinum'
      WHEN loyalty_points + FLOOR(NEW.total_amount) >= 5000  THEN 'gold'
      WHEN loyalty_points + FLOOR(NEW.total_amount) >= 1000  THEN 'silver'
      ELSE 'bronze'
    END
  WHERE id = (
    SELECT id FROM customers WHERE chat_id = NEW.customer_phone
  );
  RETURN NEW;
END;
$$;

```



## Triggers and Indexes

```
-- ============================================================
-- TAB 5: Triggers & Indexes
-- ✅ شغّله بعد الـ Functions
-- ============================================================


-- ─────────────────────────────────────────────────────────────
-- Trigger: trigger_loyalty
-- يشتغل تلقائياً لما أوردر ينتقل لـ Completed
-- ─────────────────────────────────────────────────────────────
CREATE OR REPLACE TRIGGER trigger_loyalty
AFTER UPDATE ON orders
FOR EACH ROW
WHEN (NEW.status = 'Completed' AND OLD.status != 'Completed')
EXECUTE FUNCTION update_customer_loyalty();


-- ─────────────────────────────────────────────────────────────
-- Index: فهرس البحث الغامض على اسم المنتج
-- مطلوب عشان search_products_smart تشتغل صح
-- ─────────────────────────────────────────────────────────────
CREATE INDEX IF NOT EXISTS idx_products_name_trgm
ON products USING GIN (name gin_trgm_ops);

```


## Security

```
-- ============================================================
-- TAB 6: Security (RLS)
-- ✅ شغّله آخر حاجة بعد كل حاجة فوق
-- ⚠️  متنفذهمش وانت شغال على التطوير
-- ============================================================


-- ─────────────────────────────────────────────────────────────
-- تفعيل Row Level Security
-- ─────────────────────────────────────────────────────────────
ALTER TABLE products      ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders        ENABLE ROW LEVEL SECURITY;
ALTER TABLE order_items   ENABLE ROW LEVEL SECURITY;
ALTER TABLE customers     ENABLE ROW LEVEL SECURITY;
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;


-- ─────────────────────────────────────────────────────────────
-- Policy: products — القراءة مفتوحة للكل
-- ─────────────────────────────────────────────────────────────
CREATE POLICY "products_read_all"
ON products FOR SELECT
USING (true);


-- ─────────────────────────────────────────────────────────────
-- Policy: orders — كل مستخدم يشوف أوردراته بس
-- ─────────────────────────────────────────────────────────────
CREATE POLICY "orders_own"
ON orders FOR ALL
USING (customer_phone = current_setting('request.jwt.claims', true)::json->>'phone');


-- ─────────────────────────────────────────────────────────────
-- ملاحظة: الوظائف الـ 4 معرَّفة بـ SECURITY DEFINER
-- يعني بتشتغل بصلاحيات مالكها وبتتجاوز الـ RLS
-- ده مقصود عشان البوت يقدر يكتب في الجداول
-- ─────────────────────────────────────────────────────────────

```
