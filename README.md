import random
import matplotlib.pyplot as plt

# =========================================================
# DATA (SUDAH FIX)
# =========================================================
(Kode ini adalah konfigurasi awal untuk Algoritma Genetika penjadwalan mata kuliah, di mana terdapat 5 mata kuliah (subjects) dan 5 slot waktu (times) yang sengaja disamakan jumlahnya
agar setiap mata kuliah bisa mendapat slot unik tanpa bentrok. Algoritma akan membuat 30 kandidat jadwal sekaligus (POP_SIZE), lalu memprosesnya selama 100 generasi (GENERATIONS) dengan cara memilih jadwal terbaik,
mengombinasikannya, dan sesekali mengubahnya secara acak sebesar 20% (MUTATION_RATE), terus berulang hingga ditemukan susunan jadwal yang paling optimal.)
# =========================================================
    subjects = ["AI", "DB", "WEB", "ML", "IOT"]
    
    # 🔥 ditambah agar cukup
    times = ["Pagi", "Siang", "Sore", "Malam", "Dini"]
    
    POP_SIZE = 30
    GENERATIONS = 100
    MUTATION_RATE = 0.2

# =========================================================
# INIT
# =========================================================
(Bagian ini bertugas membuat populasi awal secara acak sebagai titik mulai algoritma genetika. create_schedule() menghasilkan
satu jadwal acak berisi slot waktu untuk setiap mata kuliah, sedangkan init_population() memanggil fungsi tersebut sebanyak POP_SIZE (30 kali) 
sehingga terbentuk 30 kandidat jadwal sekaligus yang nantinya akan diseleksi dan dievolusi pada tahap berikutnya)
# =========================================================
    def create_schedule():
        return [random.choice(times) for _ in subjects]
    
    def init_population():
        return [create_schedule() for _ in range(POP_SIZE)]

# =========================================================
# HITUNG KONFLIK
(fungsi ini bertugas menghitung jumlah bentrok waktu dalam satu jadwal. Caranya dengan menelusuri setiap slot waktu — jika slot tersebut sudah pernah dipakai
(ada di used), maka dihitung sebagai konflik, jika belum maka ditambahkan ke used. Semakin kecil nilai yang dikembalikan, semakin bagus jadwalnya — nilai 0 berarti
tidak ada bentrok sama sekali (jadwal sempurna)
# =========================================================
    def count_conflicts(schedule):
        used = set()
        conflicts = 0
    
        for t in schedule:
            if t in used:
                conflicts += 1
            else:
                used.add(t)
    
        return conflicts

# =========================================================
# FITNESS
(Fungsi ini mengubah jumlah konflik menjadi nilai kelayakan (skor) sebuah jadwal. Rumusnya sederhana: dimulai dari skor sempurna 100, lalu dikurangi 20 poin 
untuk setiap konflik yang ditemukan, dengan batas minimum 0 agar skor tidak negatif. Jadi jadwal tanpa konflik mendapat skor 100, 1 konflik = 80, 2 konflik = 60, 
dan seterusnya. semakin tinggi skornya, semakin besar peluang jadwal tersebut terpilih untuk diwariskan ke generasi berikutnya)
# =========================================================
  def fitness(schedule):
      conflicts = count_conflicts(schedule)
      return max(100 - conflicts * 20, 0)

# =========================================================
# SELECTION
(Fungsi ini memilih satu jadwal terbaik menggunakan metode Tournament Selection — yaitu dengan mengambil 3 jadwal secara acak dari populasi (random.sample),
lalu memilih yang memiliki skor fitness tertinggi di antara ketiganya. Pendekatan ini meniru konsep seleksi alam: tidak semua individu bersaing sekaligus, cukup adu 3 kandidat acak 
dan yang terkuat yang lolos untuk diwariskan ke generasi berikutnya)
# =========================================================
  def selection(pop):
      return max(random.sample(pop, 3), key=fitness)

# =========================================================
# CROSSOVER
(Fungsi ini menggabungkan dua jadwal induk menjadi satu jadwal anak. caranya dengan memilih satu titik potong acak (`point`), lalu mengambil bagian awal dari induk pertama (`p1`)
dan bagian akhir dari induk kedua (`p2`) seperti menyambung dua potongan jadwal menjadi satu. tujuannya supya jadwal anak mewarisi sifat baik dari kedua induknya sehingga berpotensi 
menghasilkan solusi yang lebih optimal dari generasi sebelumnya)
# =========================================================
  def crossover(p1, p2):
      point = random.randint(1, len(p1)-1)
      return p1[:point] + p2[point:]

# =========================================================
# MUTATION
(Fungsi ini menambahkan variasi acak pada sebuah jadwal agar algoritma tidak terjebak pada solusi yang itu-itu saja. Caranya dengan menelusuri setiap slot jadwal — jika bilangan acak yang dihasilkan lebih kecil dari MUTATION_RATE (20%),
maka slot tersebut diganti dengan waktu acak yang baru. Dengan kata lain, setiap slot punya peluang 20% untuk bermutasi, sehingga algoritma tetap bisa mengeksplorasi kemungkinan jadwal baru yang mungkin lebih baik.)
# =========================================================
  def mutate(schedule):
      for i in range(len(schedule)):
          if random.random() < MUTATION_RATE:
              schedule[i] = random.choice(times)
      return schedule

# =========================================================
# DECODE
(Fungsi ini mengubah jadwal dari format mentah menjadi format yang mudah dibaca. caranya dengan menggabungkan (zip) list subjects dan schedule secara berpasangan, jadi setiap mata kuliah terpasang dengan slot waktunya masing-masing 
misalnya [("AI", "Pagi"), ("DB", "Siang"), ("WEB", "Sore"), ...]. fungsi ini murni untuk keperluan tampilan/output, tidak mempengaruhi proses algoritma sama sekali.)
# =========================================================
  def decode(schedule):
      return list(zip(subjects, schedule))

# =========================================================
# GA
(Fungsi ini adalah **inti utama algoritma genetika** yang mengorkestrasikan seluruh proses evolusi jadwal. Cara kerjanya: populasi awal dibuat, lalu setiap generasi diurutkan berdasarkan fitness
2 terbaik langsung dipertahankan (*elitism*), sisanya diisi dengan anak baru hasil `selection` → `crossover` → `mutate` hingga populasi kembali penuh.
Proses ini berulang hingga 100 generasi atau berhenti lebih awal jika sudah ditemukan jadwal dengan fitness sempurna (100) setelah generasi ke-5, sambil menyimpan riwayat fitness di `best_hist` untuk keperluan analisis perkembangan tiap generasinya.)
# =========================================================
  def GA():
      pop = init_population()
      best_hist = []
  
      print("\n===== OPTIMASI JADWAL BELAJAR =====\n")
  
      for gen in range(GENERATIONS):
  
          pop = sorted(pop, key=fitness, reverse=True)
  
          best = pop[0]
          best_fit = fitness(best)
  
          best_hist.append(best_fit)
  
          if gen % 5 == 0:
              print(f"Gen {gen:3d} | Fitness: {best_fit}")
  
          if best_fit == 100 and gen > 5:
              print("\n🎯 Jadwal optimal ditemukan!")
              break
  
          new_pop = pop[:2]
  
          while len(new_pop) < POP_SIZE:
              p1 = selection(pop)
              p2 = selection(pop)
  
              child = crossover(p1, p2)
              child = mutate(child)
  
              new_pop.append(child)
  
          pop = new_pop

    # =====================================================
    # HASIL AKHIR
    (Bagian ini menampilkan **hasil akhir setelah evolusi selesai**. Jadwal terbaik diambil dari populasi terakhir, lalu ditampilkan skor fitness-nya beserta pasangan mata kuliah dan slot waktunya masing-masing menggunakan
    `decode()`. di bagian bawah terdapat analisis otomatis, jika konflik = 0 berarti jadwal optimal berhasil ditemukan, jika masih ada konflik maka ditampilkan jumlahnya sekaligus kemungkinan penyebabnya, yaitu slot waktu yang kurang dari jumlah mata kuliah)
    # =====================================================
      best = sorted(pop, key=fitness, reverse=True)[0]
      conflicts = count_conflicts(best)
  
      print("\n===== HASIL AKHIR =====")
      print("Fitness :", fitness(best))
  
      for subj, t in decode(best):
          print(f"{subj} → {t}")
  
      print("\nPenjelasan:")
      if conflicts == 0:
          print("Tidak ada bentrok → jadwal optimal.")
      else:
          print(f"Terdapat {conflicts} bentrok waktu.")
          if len(subjects) > len(times):
              print("Penyebab: slot waktu tidak cukup.")

    # =====================================================
    # VISUAL
    (Bagian ini menampilkan grafik perkembangan fitness sepanjang proses evolusi menggunakan `matplotlib`. Data `best_hist` yang telah dikumpulkan tiap generasi diplot menjadi garis,
    sehingga bisa terlihat secara visual bagaimana kualitas jadwal meningkat dari generasi ke generasi apakah naik bertahap, cepat mencapai optimal, atau stagnan di nilai tertentu. 
    Grafik ini berguna untuk mengevaluasi performa algoritma secara keseluruhan)
    # =====================================================
      plt.figure()
      plt.plot(best_hist)
      plt.title("Perkembangan Fitness")
      plt.xlabel("Generasi")
      plt.ylabel("Fitness")
      plt.grid()
      plt.show()

# RUN
  GA()
Baris ini hanyalah perintah untuk menjalankan seluruh program
