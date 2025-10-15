# 📝 **LAPORAN IMPLEMENTASI GIT — FAST FORWARD & THREE WAY MERGE**  
### 🧑‍💻 Nama: **Anjas Setiawan**  
### 🏫 Universitas Amikom Yogyakarta

---

## 📌 Deskripsi Tugas

Tugas ini merupakan implementasi dari materi **Git Workflow** yang mencakup dua skenario utama:

 ### - Fast Forward Merge
   ➝ Membuat repository baru menggunakan `git init`, membuat branch `main` dan `develop`, lalu melakukan perubahan dan penggabungan branch menggunakan metode **Fast Forward**.
   ![alt text](asset/image1.png)
   ![alt text](asset/image2.png)
   ![alt text](asset/image3.png)
   ![alt text](asset/image4.png)
   ![alt text](asset/image5.png)
   ![alt text](asset/image6.png)
   ![alt text](asset/image7.png)
   ![alt text](asset/image8.png)


### - Pembuatan Branch Develop
Setelah berada di branch `main`, saya membuat branch baru bernama `develop` untuk melakukan pengembangan. Awalnya saya mencoba checkout ke `develop`, namun branch tersebut belum ada sehingga muncul error. Kemudian saya membuatnya dengan perintah 
![alt text](asset/image9.png)
`git checkout -b develop`.

```bash
$ git branch
* main

$ git checkout develop
error: pathspec 'develop' did not match any file(s) known to git

$ git checkout -b develop
Switched to a new branch 'develop'

git

