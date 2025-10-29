
# Echo Chatbot 

Bu repo iki farklı projeyi içerir:

1. **Yapay Zeka Destekli Chatbot**
2. **Müşteri Bilgileri API’si**

---

##  Proje 1: Yapay Zeka Destekli Chatbot 

n8n üzerinde tasarladığım iş akışlarıyla, **RAG (Retrieval-Augmented Generation)** tabanlı bir agent geliştirdim.

Bu sistem, kullanıcı taleplerini anlık olarak işleyip doğru yanıtlar üretebiliyor ve gerekli durumlarda **otomatik kayıt süreçlerini** tetikleyebiliyor.

Tüm yapıyı, **ölçeklenebilir bir mimari**, **kullanıcı dostu arayüz** ve **Docker ile izole edilmiş servisler** kullanarak, operasyonel süreci daha da hızlandıran bir çözüm haline getirdim. 

###  Proje Amacı

* Kullanıcı taleplerini anlık olarak yanıtlamak
* Potansiyel müşteri verilerini toplamak
* Otomatik kayıt süreçlerini başlatmak

###  Temel Teknolojiler

* **n8n**: İş akışlarını otomatikleştirmek ve agent davranışını yönetmek
* **Model Context Protocol (MCP)**
* **Node.js & Express**
* **Pinecone Vector Database** (RAG için)
* **Docker & DBear**: İzole edilmiş ortam ve PostgreSQL için

###  Dosya Yapısı

* `Echo-Chatbot.json` → Ana iş akışı (workflow)
* `Echo-Embedding.json` → RAG tabanlı bilgi sorgulama
* `Echo-info.json` → Pinecone veritabanına veri yükleme iş akışı
* `Echo-lead.json` → Lead toplama iş akışı
* `index.js` → MCP Server (create-user ve search tool’ları içerir)
* `package.json` → Bağımlılıklar
* `index.html` → Chatbot’un web arayüzü

---

##  Proje 2: Müşteri Bilgileri API’si 

Bu proje, **Docker üzerinde çalışan PostgreSQL** kullanarak müşteri verilerini saklayan ve yöneten RESTful bir API’dir. Chatbot’tan gelen müşteri bilgilerini işlemek ve kayıtları yönetmek için geliştirilmiştir.

###  Proje Amacı

* Kullanıcı kayıtlarını saklamak ve yönetmek
* Müşteri kurs ilgilerini takip etmek
* Chatbot ve diğer servislerle entegre çalışmak

###  Temel Teknolojiler

* **Node.js & Express**
* **PostgreSQL (Docker & DBear)**
* **dotenv**

###  Dosya Yapısı

* `index.js` → Express API sunucusu
* `init-db.js` → Veritabanı bağlantısı & tablo oluşturma
* `Customer.js` → Müşteri modeli
* `CustomerRepository.js` → Veritabanı CRUD işlemleri
* `CustomerService.js` → İş mantığı katmanı
* `CustomersController.js` → API uç noktaları
* `package.json` → Bağımlılıklar

---

##  Kurulum

### 1. Repository’yi klonlamak:
Öncelikle GitHub’daki kendi hesabındaki projeyi bilgisayarına klonlaman gerekir. Bu, projedeki tüm dosyaları ve klasörleri local bilgisayarına indirir.

### 2. MCP Server kurulumu:
MCP Server klasörüne gidip, projede tanımlı tüm bağımlılıkları yüklemen gerekir. Bu, Node.js ortamında server’ın çalışabilmesi için gerekli paketlerin yüklenmesini sağlar.

### 3. Mock Lead API kurulumu:
Mock Lead API klasörüne geçip, oradaki tüm bağımlılıkları da yüklemelisin. Bu API, müşteri bilgilerini kaydetmek ve yönetmek için çalışacak.

### 4. Veritabanı kurulumu:
PostgreSQL’i Docker üzerinden veya DBear gibi bir araç ile başlatmalısın. Proje için gerekli veritabanını oluşturup, tablo ve yapıları hazır hale getirmelisin.

### 5. Ortam değişkenlerinin yapılandırılması:
API anahtarları, PostgreSQL bağlantı bilgileri ve diğer gerekli gizli anahtarlar için .env dosyasını doldurmalısın. Bu dosya, proje çalışırken gerekli erişim bilgilerini sağlar.

---

## Çalıştırma

### 1. MCP Server’ı başlatın
MCP Server klasörüne gidip server’ı çalıştırırsın. Bu server, chatbot’un arka planda çalışmasını ve kullanıcı taleplerini işlemeye başlamasını sağlar.

### 2. Mock Lead API’yi çalıştırın
Mock Lead API klasörüne geçip API’yi başlatırsın. Bu API, chatbot’tan gelen müşteri bilgilerini alır ve veritabanına kaydeder.

### 3. n8n Workflow’larını İçe Aktarın

* n8n dashboard’unu açın
* Her workflow dosyasını sırayla import edin:

  * `info/Jot-chatbot.json`
  * `lead/jot-lead.json`
  * `info/jot-info.json`
  * `info/jot-embedding.json`

### 4. Projeyi kullanmaya başlayın
Tüm servisler çalıştığında, web arayüzü veya ilgili endpointler üzerinden chatbot ile iletişime geçebilir, müşteri kayıtlarının otomatik oluşturulmasını ve yanıt üretmeyi test edebilirsiniz.
