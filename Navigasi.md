Membuat halaman baru pada Angular
1. Membuat tampilan halaman
![1](https://user-images.githubusercontent.com/62318272/77918406-0d45f100-72c6-11ea-82e6-acbbcbaf212a.png)

2. Membuat folder di dalam app( pages: home, student,teacher). Masuk ke folder tekweb1800016031 terlebih dahulu.
   Setelah itu ketikkan perintah untuk membuat folder home didalam folder pages
   " ng generate component pages/home "
   " ng generate component pages/student "
   " ng generate component pages/teacher "
   ![2](https://user-images.githubusercontent.com/62318272/77918979-d1f7f200-72c6-11ea-8601-f697248dd698.png)

3. Setelah itu buka disublime. kemudian edit halaman home.component.html
   ![4](https://user-images.githubusercontent.com/62318272/77920674-f9e85500-72c8-11ea-9c4a-a9f65b4ed1ae.png)

   edit halaman student.component.html
   ![5](https://user-images.githubusercontent.com/62318272/77920903-42a00e00-72c9-11ea-9207-abb59cbd8640.png)

    edit halaman teacher.component.html
    ![6](https://user-images.githubusercontent.com/62318272/77921090-7da24180-72c9-11ea-87cb-aedc7d1df43b.png)

4. kemudian edit pada app-routing.module.ts
   seperti gambar dibawah ini
   ![7](https://user-images.githubusercontent.com/62318272/77921357-deca1500-72c9-11ea-9a5a-889cc4fab38b.png)

5. setelah itu ketikkan "ng serve" pada cmd
   ![8](https://user-images.githubusercontent.com/62318272/77921777-67e14c00-72ca-11ea-9013-798b9ca381df.png)

6. Ketikkan localhost:4200 pada browser
   halaman utama
   ![8](https://user-images.githubusercontent.com/62318272/77922174-e342fd80-72ca-11ea-82ab-859d9c152bc7.png)

   halaman home
   ![9](https://user-images.githubusercontent.com/62318272/77922207-f5bd3700-72ca-11ea-9dc4-971b69e12852.png)

   halaman student
   ![10](https://user-images.githubusercontent.com/62318272/77922268-0a99ca80-72cb-11ea-8a5d-56c336cb8648.png)

   halaman teacher
   ![11](https://user-images.githubusercontent.com/62318272/77922323-19807d00-72cb-11ea-8512-2d8c0582855c.png)
