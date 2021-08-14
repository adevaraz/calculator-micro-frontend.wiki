Sebelum masuk ke langkah pembuatan project sederhana ini, kita akan mengenal mengenai micro-frontend terlebih dulu.
<br>
<br>
## Micro-frontend
Istilah micro-frontend pertama kali disebut oleh Technology Radar pada tahun 2016. Pendekatan dengan menggunakan arsitektur micro-frontend ini diawali karena tim sering merasa kesulitan untuk menghindari pembuatan frontend yang monolitik.
<br>
<br>
Ide utama dari micro-frontend adalah menganggap sebuah website atau webapp terdiri dari komposisi bagian yang lebih kecil. Jadi, dengan menggunakan arsitektur micro-frontend, sebuah halaman web dibagi menjadi beberapa bagian. Tiap bagian tersebut disebut dengan micro-frontend. Bagian dalam website dibagi berdasarkan fitur atau proses bisnis yang ada. Masing-masing micro-frontend dikerjakan oleh tim yang independen dan mungkin saja menggunakan framework yang berbeda-beda sesuai kebutuhan. Secara singkatnya, arsitektur ini menerapkan konsep micro-service dalam dunia frontend.

## Contoh Ilustrasi Micro-frontend
Dalam situs Micro-frontends.org, diberikan ilustrasi seperti gambar berikut.
--image--
Dari ilustrasi tersebut, terdapat 3 micro-frontend, yaitu product, checkout, dan inspire. Ke-3 micro-frontend tersebut dikerjakan oleh tim masing-masing.

## Komponen Utama
Herrington menyatakan ada tiga komponen utama dalam arsitektur micro-frontend, yaitu:
* Micro-frontend
* Framework micro-frontend
* Halaman host, yaitu halaman yang menampung micro-frontend.

## Komuniksai Cross-application
Dalam micro-frontend ini, komunikasi antaraplikasi sebisa mungkin hanya sedikit. Hal ini karena penggunaan micro-frontend bertujuan untuk mengurangi coupling (Fowler). Namun, tidak menutup kemungkinan adanya komunikasi antaraplikasi. Dari situs Fowler, ada 3 cara komunikasi, di antaranya:
* Melalui Custom Event
* Pada React dapat menggunakan passing callback dan data downwards
* Menggunakan address bar

## Kelebihan dan Kekurangan
Penerapan suatu arsitektur tentu memiliki kelebihan dan kekurangan. Begitu pula dengan micro-frontend. Kelebihan dari penggunaan arsitektur ini adalah sebagai berikut:
* Setiap komponennya independen sehingga proses development, deployment, dan maintenance dapat dilakukan secara independen.
* Karena setiap komponen dikerjakan oleh tim khusus, maka tim fokus terhadap lingkupnya masing-masing.
* Codebase yang lebih kecil.
Sedangkan kekurangan dari arsitektur ini adalah sebagai berikut:
* Mungkin terjadinya duplikasi dependency
* Lebih kompleks