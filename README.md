# ML-031 · Clustering — Wholesale customers

لوحة تحليل تفاعلية لمشروع العملي (Machine Learning, Team ML-031).

- الداتا: UCI Wholesale customers — 440 عميل، 6 أنواع منتجات.
- الموديل: K-Means بـ k=2 على log1p ثم StandardScaler (silhouette = 0.290).
- التحقق: اتفاق 85.9% مع عمود Channel اللي اتشال من التدريب، ARI 0.51، واتفاق 90% مع Ward (ARI 0.64).
- الثبات: 50 تشغيل على عينات، ARI = 0.898 ± 0.094.

الصفحة static بالكامل (ملف واحد، من غير backend): الرسومات والتصنيف بيشتغلوا في المتصفح بنفس خطوات النوتبوك.

الرابط: https://seif665.github.io/ML031-Clustering/
