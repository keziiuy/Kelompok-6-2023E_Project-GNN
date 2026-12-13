# 🎾 Analisis Jaringan dan Prediksi Pemenang Pertandingan Tenis WTA Menggunakan Graph Neural Network
## SAINS DATA 2023 E - Kelompok 6

## 📌 Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis jaringan pertandingan tenis tunggal putri **Women's Tennis Association (WTA)** dan mengembangkan pendekatan prediksi pemenang pertandingan menggunakan **Graph Neural Network (GNN)** dengan metode *Directed Link Prediction*.

Pertandingan direpresentasikan dalam bentuk graf berarah (*directed graph*), dengan setiap **node** merepresentasikan pemain dan setiap **edge** merepresentasikan hubungan kemenangan dari pemain pemenang menuju pemain yang kalah (*winner → loser*). Representasi ini memungkinkan hubungan antarpemain dianalisis tidak hanya berdasarkan hasil pertandingan, tetapi juga berdasarkan struktur dan karakteristik jaringan.

## 🎯 Tujuan Proyek

1. Mengeksplorasi struktur jaringan pertandingan WTA melalui *Exploratory Network Analysis* (ENA).
2. Mengidentifikasi karakteristik hubungan kemenangan dan kekalahan antarpemain.
3. Menganalisis posisi dan peran pemain dalam jaringan menggunakan metrik *centrality*.
4. Mengamati perubahan aktivitas pertandingan dan hubungan kemenangan berdasarkan waktu.
5. Mengembangkan model GraphSAGE untuk memprediksi pemenang pertandingan melalui *directed link prediction*.

## 📊 Dataset

Dataset berisi riwayat pertandingan tunggal putri WTA dengan informasi pertandingan dan karakteristik pemain.

Periode data yang digunakan:
- **Training:** 2024–2025.
- **Testing:** 2026.

Sebanyak 14 atribut dipilih untuk analisis dan pemodelan, meliputi:
- Identitas pemain: `winner_id`, `loser_id`.
- Informasi pertandingan: `tourney_date`, `surface`, `tourney_level`, `score`.
- Ranking dan poin ranking: `winner_rank`, `loser_rank`, `winner_rank_points`, `loser_rank_points`.
- Karakteristik pemain: `winner_age`, `loser_age`, `winner_hand`, `loser_hand`.

## 🔍 Exploratory Network Analysis (ENA)

Analisis jaringan dilakukan untuk memahami karakteristik graf pertandingan melalui beberapa tahapan:

1. **Network Structure Analysis** — menganalisis jumlah node, edge, unique directed edges, density, serta komponen jaringan.
2. **Degree Analysis** — mengidentifikasi jumlah pemain yang pernah mengalahkan dan dikalahkan oleh setiap pemain melalui *in-degree* dan *out-degree*.
3. **Edge Weight Analysis** — menganalisis bobot hubungan kemenangan menggunakan *Game Dominance Ratio* berdasarkan perbandingan jumlah game yang dimenangkan kedua pemain.
4. **Centrality Analysis** — mengidentifikasi posisi strategis pemain menggunakan *In-Degree Centrality*, *Out-Degree Centrality*, *Betweenness Centrality*, dan *PageRank*.
5. **Temporal Network Analysis** — mengeksplorasi perubahan aktivitas pertandingan dan jumlah lawan unik yang dihadapi maupun dikalahkan pemain berdasarkan waktu.
6. **Reciprocity Analysis** — menganalisis hubungan kemenangan satu arah, hubungan timbal balik, serta frekuensi pertemuan berulang antarpemain.

## 🧠 Metode Pemodelan

Model prediksi dikembangkan menggunakan **GraphSAGE** dengan pendekatan *directed link prediction*.

- **Node:** merepresentasikan pemain tenis.
- **Directed Edge:** merepresentasikan hubungan kemenangan (*winner → loser*).
- **Node Features:** mencakup karakteristik pemain seperti usia, tangan dominan, ranking, dan poin ranking, serta informasi performa historis.
- **Edge Features:** mencakup frekuensi pertemuan, statistik kemenangan *head-to-head*, dominasi skor, dan riwayat kemenangan berdasarkan permukaan lapangan.
- **Edge Weight:** merepresentasikan dominasi pemain berdasarkan distribusi jumlah game dalam pertandingan.
- **Prediction Layer:** menggunakan Multi-Layer Perceptron (MLP) untuk menentukan arah kemenangan antara dua pemain.

Informasi historis digunakan untuk membangun jaringan dan fitur pemain, sehingga prediksi pertandingan dilakukan berdasarkan informasi yang tersedia sebelum pertandingan berlangsung.

## 🛠️ Tools & Technologies

- Python
- Pandas & NumPy
- NetworkX
- Matplotlib & Seaborn
- Scikit-learn
- PyTorch
- PyTorch Geometric
- Jupyter Notebook / Google Colab

## 📁 Repository Structure

```text
WTA-Graph-Neural-Network/
│
├── Exploratory_Network_Analysis.ipynb
│   └── Exploratory Network Analysis (ENA) & Vizualisation
│
├── source_code_ENA_GRAPHSAGE.ipynb
│   └── Graph construction, feature engineering,
│       GraphSAGE, dan directed link prediction
│
├── dataset/
│   └── Dataset pertandingan WTA (2024–2026)
│
└── README.md
```

*Catatan: Struktur folder dapat disesuaikan dengan berkas yang diunggah ke repository. Dataset tidak disertakan apabila memiliki batasan distribusi.*

## 🚀 Expected Outcome

Proyek ini diharapkan menghasilkan pemahaman mengenai pola hubungan kemenangan antarpemain WTA serta model prediksi yang mampu memanfaatkan informasi struktural jaringan dan karakteristik historis pemain. Dengan pendekatan *directed link prediction*, prediksi tidak hanya mempertimbangkan perbedaan ranking, tetapi juga hubungan historis dan pola interaksi antarpemain dalam jaringan pertandingan.

---

**Keywords:** `Graph Neural Network` · `GraphSAGE` · `Directed Link Prediction` · `Network Analysis` · `Tennis Analytics` · `WTA` · `Python`
