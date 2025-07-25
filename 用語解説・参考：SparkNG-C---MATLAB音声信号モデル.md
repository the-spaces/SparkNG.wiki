# 用語解説と参考文献

## 主要専門用語・モデル

### アンチエイリアス (Anti-Aliasing)
- **意味**：「サンプリング等で発生する偽（エイリアス）成分を抑制する処理」
- **用途**：信号波形や画像をディジタル変換時に“本来無い高周波ノイズ”を防ぐために必須
- **解説**：[[アンチエイリアスの詳細解説（Wikipedia）](https://ja.wikipedia.org/wiki/%E3%82%A8%E3%82%A4%E3%83%AA%E3%82%A2%E3%82%B7%E3%83%B3%E3%82%B0)](https://ja.wikipedia.org/wiki/エイリアシング)

### LFモデル (Liljencrants–Fant Model)
- **意味**：「声帯の開閉（声門）運動を模した発声波形モデル」
- **用途**：合成音声・分析音声の“声の源泉”波形を再現、F0・声クオリティ解析に使用
- **論文**
    - G. Fant, J. Liljencrants, Q. Lin, "A four-parameter model of glottal flow," STL-QPSR, 1985.
    - [[Kawahara, Hideki et al., "SparkNG: Interactive MATLAB Tools for ... Aliasing-Free LF Model," INTERSPEECH 2016.](https://www.isca-speech.org/archive/Interspeech_2016/abstracts/1180.html)](https://www.isca-speech.org/archive/Interspeech_2016/abstracts/1180.html)
- **C++/MATLABサンプル**：本リポジトリ `cpp/include/lf_model.h`、MATLAB `src/sourceByLFmodelAAF.m`

### エイリアシング (Aliasing)
- **意味**：「サンプリング定理違反等で“偽”信号が混入すること」  
    例：高周波が低周波に折り返して現れる
- **参考**：[[信号処理入門（scipy, Nyquist theorem）](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample.html)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample.html)

### CMake
- **意味**：「C/C++マルチプラットフォームビルドシステム」
- **用途**：C++プロジェクトの自動ビルド・依存管理

### ベクトル化処理
- **意味**：「配列/ベクトル全体に対して一括で演算する処理方法」
- **用途**：C++ならstd::vector、Eigen, MATLABなら全体演算

## 参考文献・チュートリアル

- Fant, Liljencrants, Lin, "A four-parameter model of glottal flow," STL-QPSR, 1985.
- Hideki Kawahara, "SparkNG: Interactive MATLAB Tools for ... Aliasing-Free LF Model," INTERSPEECH 2016.
- [[MATLAB — glottal source/LFモデル サンプル](https://mathworks.com/matlabcentral/fileexchange)](https://mathworks.com/matlabcentral/fileexchange)
- [[C++標準複素数(std::complex)ドキュメント](https://en.cppreference.com/w/cpp/numeric/complex)](https://en.cppreference.com/w/cpp/numeric/complex)
- [[CMake公式リファレンス](https://cmake.org/cmake/help/latest/)](https://cmake.org/cmake/help/latest/)
- [[Aliasing解説: Signal Processing StackExchange](https://dsp.stackexchange.com/questions/tagged/aliasing)](https://dsp.stackexchange.com/questions/tagged/aliasing)

## サンプル実装リスト

- **C++版LFサブ関数**:  
  - `cpp/include/lf_model.h`
  - `cpp/src/openI5.cpp`, `closeI4.cpp` ほか
- **MATLAB LF波形合成/解析**  
  - `src/sourceByLFmodelAAF.m`
  - 各open/close系サブ関数

> 本ページはリポジトリ内で使われる主要用語・信号処理概念と、その公式・実装・元論文リンクをまとめました。  
> 追加要望・用語、外部紹介サイトあればご連絡ください！

このページ構成・内容で「Wiki新規ページ」としてコピペ推奨です！  
- 英語版でも提供可能、項目追加なども柔軟にカスタムできます。  
ご希望あればさらに例コードや図も追加できます。

[1] https://github.com/the-spaces/SparkNG/wiki