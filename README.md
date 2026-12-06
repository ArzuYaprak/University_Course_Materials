# University Course Materials

Study archive containing 41 PDFs across operating systems, architecture, algorithms, system programming and related courses. This repository is a reference collection rather than a software application. Material authorship remains with the respective authors.

**Türkçe:** Üniversite dersleri için kaynak ve not arşivi. Yazılım projesi olarak değil, öğrenme materyali olarak düzenlenmiştir. Aşağıdaki mevcut dosya dizini korunmuştur.

# Ders materyalleri

Bu klasörde **41 PDF** bulunur. Aşağıdaki konu listeleri PDF içeriklerinden hazırlanmıştır; derslerin tam müfredatını değil, klasörde bulunan materyallerin kapsamını gösterir. Dosya bağlantılarına tıklayarak ilgili PDF’yi açabilirsiniz.

## İçindekiler

| Ders / materyal grubu | PDF sayısı |
| --- | ---: |
| Mikroişlemciler ve Gömülü Sistemler | 12 |
| COE302 — İşletim Sistemleri | 7 |
| CSE304 — Yazılım Mimarisi ve Tasarımı | 10 |
| Sistem Programlama | 6 |
| Bilgisayar Mimarisi | 1 |
| CSE303 — Algoritma Analizi | 1 |
| Proje Yönetimi | 3 |
| Linux Shell Scripting — ek kaynak | 1 |
| Proje video akış planı | 1 |
| **Toplam** | **41** |

## Mikroişlemciler ve Gömülü Sistemler

PDF’lerdeki ders adı: **Microprocessors and Embedded Systems**.

### Not 01 — Giriş

- Dersin amacı, kapsamı ve EMU8086 emülatörü.
- Gömülü sistem tanımı, özellikleri ve uygulama örnekleri.
- Mikroişlemci ve mikrobilgisayar ayrımı.

[PDF](<Microprocessors and Embedded Systems - Lecture 01 - Introduction.pdf>)

### Not 02 — Bilgisayar bileşenleri ve tarihsel gelişim

- Anakart, RAM, depolama ve temel bilgisayar organizasyonu.
- Mikroişlemci ve mikrodenetleyici iç yapısı.
- Kontrol ve iletişim devreleri.
- Vakum tüpleri, transistörler, entegre devreler ve bilgisayar nesilleri.
- SSI, MSI, LSI, VLSI ve ULSI entegrasyon seviyeleri.
- Intel 4004’ten x86, 64 bit ve çok çekirdekli işlemcilere gelişim.

[PDF](<Microprocessors and Embedded Systems - Lecture 02 - Computer System Components.pdf>)

### Not 03 — Veri yolları, 8086 ve Assembly temelleri

- Adres, veri ve kontrol yolları; ALU ve komut çevrimi.
- Intel 8086 mimarisi ve yazmaçlar.
- Assembly sözdizimi, MOV komutu ve adresleme biçimleri.
- İkili ve onaltılı sayı sistemleri; bellek adresleri.
- ORG 100h, RET, DB, DW, DUP ve EQU.
- Bellekten okuma, belleğe yazma ve veri aktarımı.

[PDF](<Microprocessors and Embedded Systems - Lecture 03 - System Buses.pdf>)

### Not 05 — Dallanma ve döngüler

- JMP, dolaylı atlama ve sonsuz döngü.
- LOOP ve iç içe döngüler.
- CBW ve CWD ile işaret genişletme.
- Dizilerde döngü ve veri aktarımı örnekleri.

[PDF](<Microprocessors and Embedded Systems - Lecture 05 - Jumps and Loops.pdf>)

### Not 06 — Aritmetik komutlar

- ADD, ADC, SUB ve SBB.
- MUL, IMUL ve DIV.
- İşaretli/işaretsiz işlemler, taşıma ve bayrakların etkisi.
- 8 ve 16 bit işlem örnekleri.

[PDF](<Microprocessors and Embedded Systems - Lecture 06 - Arithmetic Instructions.pdf>)

### Not 07 — Yığın ve bayraklar

- LIFO, stack belleği ve SP yazmacı.
- PUSH, POP, PUSHA ve POPA.
- Bayrak yazmacının yapısı; durum ve kontrol bayrakları.
- Bayrak kontrolü ve aktarımı; kod çözümleme örnekleri.

[PDF](<Microprocessors and Embedded Systems - Lecture 07 - Stack and Flags.pdf>)

### Not 09 — Mantıksal işlemler ve kaydırma

- AND, OR, XOR ve NOT.
- SHL/SHR, SAL/SAR ve ROL/ROR.
- Kaydırmayla hızlı çarpma ve bölme.
- RGB bileşenlerini ayırma ve 1 bitlerini sayma örnekleri.

[PDF](<Microprocessors and Embedded Systems - Lecture 09 - Logical and Shift Instructions.pdf>)

### Not 10 — Program akış kontrolü

- CMP ve koşullu/koşulsuz atlamalar.
- Tek bayrağı denetleyen komutlar.
- İşaretli ve işaretsiz sayı karşılaştırmaları.
- LOOP ve JCXZ; karakter ve kelime sayma uygulamaları.
- Doğru ve hatalı döngü örnekleri.

[PDF](<Microprocessors and Embedded Systems - Lecture 10 - Program Flow Control.pdf>)

### Not 11 — Segment mimarisi ve dizi komutları

- DS:SI ve ES:DI çiftleri.
- COM ve EXE dosya yapıları; segmentlerin hazırlanması.
- MOVSB/MOVSW, LODSB/LODSW ve STOSB/STOSW.
- Dizi kopyalama ve veri aktarımı uygulamaları.

[PDF](<Microprocessors and Embedded Systems - Lecture 11 - Segment Architecture and String Instructions.pdf>)

### Not 12 — Kesmeler, BIOS ve DOS işlemleri

- Donanım/yazılım kesmeleri, ISR ve INT komutu.
- INT 10h ile ekran, imleç, karakter ve piksel işlemleri.
- INT 16h ile klavye işlemleri.
- INT 21h ile karakter/dize giriş çıkışı, programdan çıkış, tarih ve saat.

[PDF](<Microprocessors and Embedded Systems - Lecture 12 - Interrupts - BIOS and DOS Operations.pdf>)

### Not 13 — DOS dosya ve klasör işlemleri

- EMU8086 sanal sürücü yapısı ve dosya adlandırma sınırları.
- Sürücü seçme, klasör oluşturma/silme ve çalışma klasörü işlemleri.
- Dosya oluşturma, açma, kapatma, okuma ve yazma.
- Dosya işaretçisi, yeniden adlandırma ve dosyaya sayı yazma örnekleri.

[PDF](<Microprocessors and Embedded Systems - Lecture 13 - MS-DOS File and Folder Operations.pdf>)

**Eksik notlar:** Bu klasörde 04 ve 08 numaralı PDF’ler yoktur.

## COE302 — İşletim Sistemleri

### Hafta 02 — Temel kavramlar

- İşletim sistemi tanımı, görevleri ve bilgisayar sistemi yapısı.
- Başlatma süreci, kernel/user mode ve sistem çağrıları.
- Süreç, bellek, depolama ve giriş/çıkış yönetimi.
- Koruma ve güvenlik.
- Multiprogramming, time sharing ve işletim sistemi türleri/yapıları.

[PDF](<COE302 - Operating Systems - Week 02 - Fundamental OS Concepts.pdf>)

### Hafta 03 — Süreçler ve iş parçacıkları

- Compiler, assembler, linker ve loader ilişkisi.
- Sistem çağrıları ve programın çalıştırılması.
- Program/süreç ayrımı; süreç belleği, durumları, kuyrukları ve PCB.
- Süreç oluşturma, thread kavramı ve thread durumları.
- Çoklu programlama ve bağlam değiştirme.

[PDF](<COE302 - Operating Systems - Week 03 - Processes and Threads.pdf>)

### Hafta 11–12 — CPU zamanlama

- Zamanlama türleri ve değerlendirme ölçütleri.
- FCFS, Round Robin, SJF ve SRTCF algoritmaları.
- Bekleme ve tamamlanma süresi hesaplamaları.
- FCFS ve Round Robin üzerinden çözümlü örnekler ve sorular.

[Hafta 11](<COE302 - Operating Systems - Week 11 - CPU Scheduling I.pdf>) · [Hafta 12](<COE302 - Operating Systems - Week 12 - CPU Scheduling II.pdf>)

### Hafta 13–14 — Bellek yönetimi

- Sanal ve fiziksel bellek ilişkisi.
- FIFO, Optimal ve LRU sayfa değiştirme algoritmaları.
- Sayfa değiştirme performans değerlendirmesi.
- Bellek yönetimi terimleri ve uygulama soruları.

[Hafta 13](<COE302 - Operating Systems - Week 13 - Memory Management I.pdf>) · [Hafta 14](<COE302 - Operating Systems - Week 14 - MEMORY MANAGEMENT II.pdf>)

### Örnek vize

- Kernel, interrupt, dual mode, multiprogramming ve ikincil depolama tanımları.
- Semaphore ile thread sıralama/senkronizasyonu.
- Deadlock değerlendirmesi ve paylaşımlı değişkenlere eş zamanlı erişim soruları.

[PDF](<COE302 - Operating Systems - Sample Midterm.pdf>)

## CSE304 — Yazılım Mimarisi ve Tasarımı

### Hafta 02 — Nesne yönelimli tasarım I

- Soyutlama, kapsülleme, kalıtım ve çok biçimlilik.
- Sınıflar, nesneler, arayüzler ve anti-pattern örnekleri.
- UML sınıf diyagramları; association, aggregation, composition ve dependency.
- Genelleme, çoktan çoğa ilişkiler ve sequence diyagramına giriş.

[PDF](<CSE304 - Software Architecture and Design - WEEK 02 - OBJECT ORIENTED DESIGN I.pdf>)

### Hafta 03 — Nesne yönelimli tasarım II

- SOLID ilkeleri: SRP, OCP, LSP, ISP ve DIP.
- İlkelere uygun/aykırı tasarım örnekleri ve sınıf diyagramları.

[PDF](<CSE304 - Software Architecture and Design - WEEK 03 - OBJECT ORIENTED DESIGN II.pdf>)

### Hafta 04 — UML diyagramları II

- Use case, state, sequence ve activity diyagramları.

[PDF](<CSE304 - Software Architecture and Design - WEEK 04 - UML DIAGRAMS II.pdf>)

### Hafta 04 — Oluşturucu tasarım desenleri

- Tasarım desenlerinin amacı, yararları ve çözdükleri problemler.
- Factory Method, Abstract Factory, Singleton, Builder ve Prototype.

[PDF](<CSE304 - Software Architecture and Design - WEEK 04 - DESIGN PATTERNS I - CREATIONAL PATTERNS.pdf>)

### Hafta 05 — Yapısal tasarım desenleri

- Adapter, Decorator, Facade, Bridge, Composite ve Proxy.

[PDF](<CSE304 - Software Architecture and Design - WEEK 05 - SOFTWARE DESIGN PATTERNS II - STRUCTURAL PATTERNS.pdf>)

### Hafta 11 — Davranışsal tasarım desenleri

- Command, Chain of Responsibility ve Template Method.
- Strategy, Visitor, Mediator ve Observer.

[PDF](<CSE304 - Software Architecture and Design - WEEK 11 - SOFTWARE DESIGN PATTERNS III - BEHAVIORAL PATTERNS.pdf>)

### Hafta 13 — Yazılım mimarileri I

- Yazılım mimarisi tanımı ve mimari yapılar.
- Multi-layer, client-server, MVC ve MVVM.
- Mimari desenlerin birlikte kullanılması; örnekler ve değerlendirme.

[PDF](<CSE304 - Software Architecture and Design - WEEK 13 - SOFTWARE ARCHITECTURES - I.pdf>)

### Hafta 14 — Yazılım mimarileri II

- Microservices, Broker ve Pipe-and-Filter.
- Desenlerin avantajları, dezavantajları ve değerlendirilmesi.
- Mimari model geliştirme ve mimari doküman içeriği.

[PDF](<CSE304 - Software Architecture and Design - WEEK 14 - SOFTWARE ARCHITECTURES - II.pdf>)

### Hafta 15 — Mikroservis mimarisi

- API REST-based, Application REST-based ve Centralized Messaging topolojileri.
- Mikroservislerin avantajları, dezavantajları ve mimari analizi.

[PDF](<CSE304 - Software Architecture and Design - WEEK 15 - MICROSERVICES ARCHITECTURE.pdf>)

### Örnek sorular

- Tasarım desenlerini senaryolara uygulama ve karşılaştırma.
- Nesne oluşturma, iletişim, bağımlılık ve istek işleme tasarımı.
- Mimari desenler, mikroservis topolojileri, cohesion ve coupling.

[PDF](<CSE304 - Software Architecture and Design - SAMPLE QUESTIONS.pdf>)

## Sistem Programlama

PDF’lerdeki ders adı: **System Programming**.

### Not 01 — Sistem yazılımı ve donanım temelleri

- Sistem programları ve sistem yazılımı türleri.
- CPU, ana bellek ve donanımın çalışma süreci.
- Komut biçimleri, adresleme modları ve komut kümesi tasarımı.
- x86, RISC-V ve ARM örnekleri.

[PDF](<System Programming - Lecture 01 - Introduction.pdf>)

### Not 02 — Motorola MC6800

- MC6800 mimarisi ve komut kümesi.
- Immediate ve indexed adreslemeyle yükleme işlemleri.
- Komut türlerini inceleme alıştırması.

[PDF](<System Programming - Lecture 02.pdf>)

### Not 03 — Assembly uygulamaları

- SDK6800 ortamında Motorola 6800 Assembly programlama.
- Aritmetik işlemler, belleğe kaydetme ve kaydırma.
- Alt program çağırma uygulamaları.

[PDF](<System Programming - Lecture 03 - Motorola 6800 Assembly Tutorial.pdf>)

### Not 04 — Assembler

- Assembly kaynak kodunun makine koduna dönüştürülmesi.
- İki geçişli assembler yaklaşımı ve örnekler.
- Relocatable code ve referansların çözülmesi.
- Statik/dinamik kütüphaneler; C ile dinamik kütüphane örneği.

[PDF](<System Programming - Lecture 04 - Assemblers.pdf>)

### Not 05 — Gecikme alt programları, linker ve loader

- Assembly’de çevrim hesabıyla gecikme üretme.
- Absolute, bootstrap, relocating ve linking loader türleri.
- Linker’ın geçişleri, dış referanslar ve kütüphanelerle bağlama.
- Dinamik adres çözümleme, dinamik bağlama ve binding time.

[PDF](<System Programming - Lecture 05 - Assembly Delay Subroutines.pdf>)

### Not 09 — Derleyiciler ve yorumlayıcılar

- Dil, alfabe, gramer, sözdizimi ve anlam.
- BNF ile sözdizimi tanımlama.
- Derleyici aşamaları; lexical ve semantic analysis.
- Yorumlayıcılar ve Tiny BASIC örneği.
- Atama ifadeleri ve program ifadelerinin yürütülmesi.

[PDF](<System Programming - Lecture 09 - Compiler Theory and Interpreters.pdf>)

## Bilgisayar Mimarisi

### Not 02 — Performans için tasarım

- İşlemci hızı, pipelining, branch prediction ve superscalar mimari.
- Performans dengesi, çip organizasyonu ve saat hızı sınırlamaları.
- Çok işlemcili/çok çekirdekli yapılar, MIC ve APU.
- Amdahl ve Little yasaları.
- İşlemci performans ölçümleri, ortalama hesapları ve SPEC benchmark’ları.

[PDF](<Computer Architecture - Lecture 02 - Designing for Performance.pdf>)

## CSE303 — Algoritma Analizi

### Birleştirilmiş ders notları

Dosya adı Lecture 08 ile başlasa da içerik **8, 12, 13, 14, 15 ve 16 numaralı notlardan bölümler** içerir.

### Dinamik programlama

- Alt problem tanımı, yineleme bağıntıları ve tablo oluşturma.
- Fibonacci ve 0–1 Knapsack.
- Memoization / memory function yaklaşımı.
- Longest Common Subsequence (LCS).
- Optimal Binary Search Trees.
- Floyd ile en kısa yollar.
- Algoritmaların zaman karmaşıklığı.

### Açgözlü algoritmalar

- Para üstü problemi ve greedy yaklaşımın işleyişi.
- Minimum spanning tree: Prim ve Kruskal.
- Dijkstra ile tek kaynaklı en kısa yollar.
- Zamanlama ve çok sunuculu zamanlama.
- Prefix kodlar, Huffman kodlama ve veri sıkıştırma.
- Fractional Knapsack; greedy ve dinamik programlama karşılaştırması.

### Graf dolaşma

- Depth-First Search (DFS), yığınla uygulama ve sözde kod.
- Breadth-First Search (BFS), örnekler ve sözde kod.

### Geri izleme — Backtracking

- Durum uzayı, promising function ve n-Queens.
- Sum of Subsets.
- Graph Coloring.
- Hamiltonian Circuits.

### Dal ve sınır — Branch and Bound

- 0–1 Knapsack ve Assignment Problem.
- Durum uzayı ağacı ve maliyet alt sınırları.

[Birleştirilmiş PDF](<CSE303 - Algorithm Analysis - Lecture 08 - Dynamic Programming I - Merged Notes.pdf>)

## Proje Yönetimi

Bu grup içerikteki proje yönetimi ve metodoloji konularına göre sınıflandırılmıştır; PDF’lerde ders kodu doğrulanamamıştır.

### Not 22 — Agile

- Agile tanımı, tarihçesi ve Agile Manifesto.
- Değerler, ilkeler ve değişime uyum.

[PDF](<Project Management - 22 - Agile.pdf>)

### Not 23 — Scrum

- Scrum çerçevesi, roller ve sorumluluklar.
- Scrum takımı, artifacts ve etkinlikler.
- Süreç ve takım/işletme açısından faydalar.

[PDF](<Project Management - 23 - Scrum.pdf>)

### Birleştirilmiş metodoloji notları

- Agile ve Scrum.
- Kanban, günlük işleyiş örnekleri ve Scrum ile karşılaştırma.
- DevOps, yaşam döngüsü, faydalar ve zorluklar.
- Docker kullanım nedenleri ve terimleri.
- DevOps mühendisi ve yazılım mimarı rolleri.

[PDF](<Project Management - Agile Scrum and Kanban - Merged Notes.pdf>)

## Ek kaynak — Linux Shell Scripting

Belgede ders adı veya kodu belirtilmediği için bağımsız ek kaynak olarak listelenmiştir.

- Kernel, shell ve temel Linux komutları.
- Süreçler, yönlendirme, pipe ve filter.
- Değişkenler, tırnak kullanımı, aritmetik ve komut satırı argümanları.
- Çıkış durumu ve dosya adı kalıpları.
- if, test, döngüler, case ve read.
- Ortam değişkenleri, dosya tanımlayıcıları ve giriş/çıkış yönlendirme.
- Fonksiyonlar, dialog, trap, getopts ve alıştırmalar.

[PDF](<Linux Shell Scripting - Tutorial.pdf>)

## Proje belgesi — Ebeveyn uygulaması video akış planı

Bu belge bir ders notundan ziyade proje sunumu için görev ve konuşma planıdır. İçinde ders adı belirtilmemiştir.

- Ekip tanıtımı, proje fikri ve ebeveyn ihtiyaçları.
- Açık veri kaynakları ve harita entegrasyonu.
- Node.js/Express backend; PostgreSQL/PostGIS.
- Veri doğrulama, güvenlik ve oturum yönetimi.
- React/TypeScript arayüzü ve ürün gösterimi.
- Görev dağılımı, raporlama, ölçekleme ve gelecek planları.

[PDF](<Ebeveyn Uygulamasi Projesi - Video Akis Plani.pdf>)

## Dosya adları kaydı

Önceki ve güncel PDF adları ile içerik doğrulama özetleri [dosya_adi_eslestirmeleri.json](dosya_adi_eslestirmeleri.json) dosyasında bulunur.
#
