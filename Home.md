<p align="center">
  <a href="https://i.ibb.co/BPMJqbh/LOGO-SCB-WEB.png">
    <img alt="logo" src="https://i.ibb.co/BPMJqbh/LOGO-SCB-WEB.png" width="60" />
  </a>
</p>
<h1 align="center">
  WEB HUMAS dan Single Sign On
</h1>

Kami mengerjakan 2 jenis sistem berbeda yang pertama adalah website humas dan Single Sign On.

### Website Humas

Deskripsi :

> Website humas adalah website yang diakses oleh pengguna umum untuk mengetahui profil sekolah cendekia baznas, kabar terkini mengenai sekolah, informasi umum mengenai sekolah dan informasi-informasi lain yang menjadi identitas sekolah cendekia baznas. 


### Ruang Lingkup Pengembangan
  - Melakukan Requirement Analysis dan Design Sistem
  - Merancang Prototipe Desain
  - Pengembangan Antar Muka Sistem beserta seluruh komponen dan laman
  - Menyambungkan View dengan Model melewati penggunaan Graphql API
  - Merancang skema database
  - Deployment di Gatsby Cloud dan Netlify. Hanya berlaku sementara kalau masih menggunakan fitur incremental building. Selanjutnya harus manual build message dari developer

#### Usecase Diagram

Usecase diagram kami adalah

#### Activity Diagram

Usecase diagram kami adalah

#### Class Diagram

Usecase diagram kami adalah

### Fitur-Fitur 

Secara garis besar kami membagi fitur kami menjadi 4 kelompok utama berdasarkan navigasi utama pada laman. 

#### 1. Laman Utama

Laman utama Sendiri merupakan sebuah page yang menampung highlight berupa komponen-komponen yang berada pada fitur lain seperti fitur kabar terkini, instagram dll. Berikut fitur-fitur yang berada pada laman utama

| Nama Fitur | Penjelasan | Gambar |
| ------ | ------ | ------ |
|Countdown |  | |
| | | |
| | | |
This text you see here is *actually* written in Markdown! To get a feel for Markdown's syntax, type some text into the left window and watch the results in the right.

### Konsep OOP


- **Encapsulation** --> pemodelan (model di contentful atau sso)
- **Inheritance** --> import komponen dari components
- **Polymorphism** --> komponen yang fungsinya bisa berubah ubah, contohnya mungkin penggunaan komponen yg sama tapi fungsi dan bentuknya beda beda kek card, button, breadcrumb, jumbotron

### Design Pattern

1. **PRPL pattern**


2. **MVC Pattern**


3. `Anti Pattern` : **Stovepipe Enterprise**


### Tech

Dalam mengembangkan website humas cendekia kami menggunakan dan membutuhkan 

* [Node JS] - Untuk NPM
* [React] - JS library untuk User Interface
* [Gatsby] - Static site generator untuk React
* [Contentful] - graphql API Content Management System
* [Netlify] - Hosting



### Local Installation

Web ini membutuhkan [Node.js](https://nodejs.org/) untuk dapat berjalan.

Install Dependencies kemudian 

```sh
$ cd gatsby-blog
$ checkout scb-web
$ npm install 
```

Buat file `.env.development` pada `root`. Isi dengan production environments...

```sh
GATSBY_GRAPHQL_IDE=playground
CONTENTFUL_SPACE_ID=n2o2oyh78lcv
CONTENTFUL_ACCESS_TOKEN=yNw9k6la9B3Q06h04menoajN6zNllx-ifEK1E8Ia5GU
```

Kemudian Jalankan aplikasi dengan 

```sh
$ npm run develop
```

Buka `localhost:*assignedport*` umumnya `localhost:8000`

### Hosting

Aplikasi ini menggunakan layanan cloud computing untuk hosting bernama *Netlify*. *Netlify* menyediakan layanan continous integration dan deployment pipeline yang memungkinkan  


### Project Resources

Anda dapat mengakses 

|  | Platform | Link |
| ------ | ------ | ------ |
| | Google Drive | [plugins/dropbox/README.md][PlDb] |
| | Figma | [plugins/dropbox/README.md][PlDb] |
| | GitHub Humas | [plugins/github/README.md][PlGh] |
| | GitHub SSO | [plugins/github/README.md][PlGh] |
| | Trello | [plugins/onedrive/README.md][PlOd] |
| | Gantt Chart | [plugins/medium/README.md][PlMe] |
| | Calendar | [Link](https://prod.teamgantt.com/gantt/export/ics/ics.php?ids=MY-ACTIVE&users=12270085&hide_completed=1&auth=12270085-c5b5467f1fa48f6e309fceff8aa69410&rand=179190) |

# Team Kami

Project Manager : Yasmin Salamah - G64170108

##### UI/UX Researcher dan Designer

In Charge :

**Wanda Azizah Yasin** - G64170027 - **UI/UX Researcher dan Designer**
**Muhammad Nur Hidayat** - G64170070 - **UI Designer dan Engineer**

Perkerjaan yang dilakukan :

1. Menggali NEEDS, PAINS dan GOALS lewat wawancara langsung dengan klien
2. Menentukan Requirements desain
3. Meminta dan mengorganisir konten website kepada klien
4. Membuat Information Architecture (IA)
5. Membuat Wireframes
6. Menentukan styleguide projects
7. Membuat Mockup High Fidelity
8. Berkoordinasi dengan Front End Engineers perihal aturan desain


##### Engineers

Front End - In Charge :

**Wahyudi Putra** - G64170053 - **Front End Engineer**
**Avrienta Nouva Eka Putri** - G64170028 - **Front End Engineer**
**Anisa Nurjanah** - G64170006 - **Front End Engineer**
**Qarry Atul Chairunnisa** - G64170014 - **Front End Engineer**
**Muhammad Nur Hidayat** - G64170070 - **UI Designer dan Engineer**

Perkerjaan yang dilakukan :

1. Membuat tampilan tiap pages /~.js
2. Membuat tampilan tiap components /~.js
3. Membuat .scss files untuk component/pages
4. Linking pages
5. Querying data menggunakan useStaticQuery()
6. Structuring Hooks
7. Static image referencing
8. Jumlah files components 20+
9. Jumlah files pages 15+

BackEnd and Project Management - In Charge :

**Muhammad Rifqi Prabantoro** - G64170079 - **Fullstack Engineer**
**Yasmin Salamah** - G64170108 - **PM dan Fullstack Engineer**

Perkerjaan yang dilakukan :

1. Team’s Tasks Management
2. Git Branch Management
3. Contentful Management
4. Data Sourcing and Querying
5. Deployment
6. Deployment to GatsbyCloud
7. Deployment to Netlify
8. Build Triggering and Cache Deleting

# Team Kami SSO

**Muhammad Rifqi Prabantoro** - G64170079 - **Fullstack Engineer**
**Yasmin Salamah** - G64170108 - **PM dan Fullstack Engineer**
**I Nyoman Rai Widartha** - G64170105 - **Backend Engineer**

1. Membuat Skema DB dan Implementasi di mongoDB dan Menyimpan session di redis
2. Menghasilkan Token JWT
3. Autentikasi : Membuat REST API 

```
POST /api/auth/login
POST /api/auth/register
GET /api/sso/logout
GET /api/auth
GET /api/auth?q={"role": "pembina"}
```

4. Broker Management Membuat REST API 

```
POST /api/broker
DELETE  /api/broker/{id}
PATCH /api/broker/{id}
GET /api/broker
```

5. Deployment Modul







