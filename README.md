🚀 Laporan Implementasi Git – Fast Forward & Three Way Merge
- nama:Anjas Setiawan
- nama panggilan:anjas
________________________________________
📌 Deskripsi Tugas
Tugas ini merupakan implementasi dari materi Git Workflow yang mencakup:
1.	Inisialisasi repository baru (git init)
2.	Pembuatan branch parent (main) dan child (develop)
3.	Simulasi merge dengan metode Fast Forward Merge
4.	Simulasi Three Way Merge dan penyelesaian merge conflict
5.	Pembuatan laporan berupa dokumentasi (README.md) pada branch main
________________________________________
🌿 1. Skenario Fast Forward Merge
Langkah-langkah:
1.	Membuat folder project baru
2.	git init
3.	Membuat file awal (index.html) dan melakukan commit pertama di branch main.
4.	Membuat branch baru develop
5.	git branch develop
6.	git checkout develop
7.	Melakukan perubahan di branch develop dan commit perubahan tersebut.
8.	Kembali ke branch main dan melakukan Fast Forward Merge
9.	git checkout main
10.	git merge develop
11.	Menambahkan remote repository
12.	git remote add origin git@github.com:anjassetiawan539/-Fast-Forward-.git
13.	git push -u origin main
📸 Screenshots:
Berikut dokumentasi proses Fast Forward Merge:

________________________________________
🔀 2. Skenario Three Way Merge
Langkah-langkah:
1.	Melakukan clone repository dari GitHub
2.	git clone git@github.com:anjassetiawan539/tugas-git_threewaymerge.git
3.	Membuat branch baru feature-update dari main
4.	git checkout -b feature-update
5.	Melakukan perubahan pada file (misalnya main.js) dan commit.
6.	Berpindah ke branch main dan membuat perubahan lain di file yang sama.
7.	Saat melakukan merge:
8.	git merge feature-update
Terjadi merge conflict.
9.	Menyelesaikan konflik secara manual, lalu commit hasil penyelesaiannya.
10.	Melakukan pull request (PR) ke branch main melalui GitHub.
11.	Reviewer: @anjassetiawan539
Assignee: Anjas Setiawan
Setelah direview, PR dikonfirmasi dan di-merge.
📸 Screenshots:


________________________________________
🧾 3. Kesimpulan
Dalam tugas ini saya telah berhasil:
•	Melakukan Fast Forward Merge tanpa konflik.
•	Melakukan Three Way Merge dengan penyelesaian konflik manual.
•	Membuat Pull Request (PR) dan melakukan merge melalui GitHub.
•	Menyusun laporan ini dalam file README.md di branch main.
________________________________________
🧠 Pembelajaran yang Didapat
•	Memahami perbedaan antara Fast Forward Merge dan Three Way Merge.
•	Mengetahui cara mengatasi merge conflict di Git.
•	Mempelajari alur kolaborasi melalui branching, PR, dan review.
•	Meningkatkan pemahaman tentang manajemen versi dalam workflow Git.

