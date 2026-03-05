# absensi-fakegps
deteksi fake gps dengan android

2️⃣ Persiapan Project Android di GitHub Codespaces
Langkah 3: Buat Gradle Wrapper

Di Codespace terminal:

gradle wrapper
absensi-fakegps/
 └─ app/
     └─ src/main/java/com/yourname/absensi/MainActivity.kt
 └─ build.gradle
 └─ settings.gradle

 Tambahkan dependency JDBC MariaDB di build.gradle:

dependencies {
    implementation 'org.mariadb.jdbc:mariadb-java-client:3.1.4'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3'
}

