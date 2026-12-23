# TDDFT Spectrum Viewer

**Live app / 公開ページ: https://ken1yama.github.io/tddft-spectrum-viewer/**

関連ツール / Related tool: [Gaussian / ORCA Output Parser](https://ken1yama.github.io/gaussian-orca-parser/)([GitHub](https://github.com/ken1yama/gaussian-orca-parser))— 複数ファイルのエネルギー・NImag などを表にまとめ、エネルギー差も計算して CSV 出力 / tabulate energies, NImag etc. across many files, compute energy differences, export CSV

[English](#english) | [日本語](#日本語)

---

## English

A browser-based tool that reads the TDDFT output (`.out` / `.log`) of Gaussian and shows the transition table and the UV-Vis spectrum, in the spirit of GaussSum. It is a single static file (`index.html`) with no dependencies and no server.

**Your files never leave your computer** – everything is processed inside the browser.

### Usage

1. Open the [live app](https://ken1yama.github.io/tddft-spectrum-viewer/) – nothing to install or download. (You can also save `index.html` and open it locally, or host it on any static web server.)
2. Drop a Gaussian output file onto the page, or choose it with the button.
3. Adjust the spectrum and download what you need.

### Features

- **Transition table** – energy (cm⁻¹, eV), wavelength, oscillator strength, symmetry, and the major / minor orbital contributions (`H-1->LUMO (42%)` style). The major-contribution threshold is adjustable (default 10 %).
- **Calculation details** – route section, functional, basis set, solvent model, charge, multiplicity, formula, point group, number of basis functions, electrons / HOMO number, SCF and TD energies, and, when present, ZPE, enthalpy, Gibbs energy, imaginary frequencies, optimization status, termination status and elapsed time.
- **Spectrum** – Gaussian or Lorentzian band shape; x axis in nm, eV or 10³ cm⁻¹; left / right edge, FWHM (cm⁻¹ or eV), optional reversed x axis; optional y-axis maxima for ε and for the oscillator-strength bars; figure width / height and font sizes. The range is adjusted automatically every time a file is loaded.
- **Transition dipole moments** – a rotatable 3D molecular view with an arrow for the selected state (degenerate states together), components and magnitude in a.u. and Debye, and PNG export. The arrow length is proportional to |μ|; its sign is arbitrary. Arrow colours, lengths and width can be adjusted. Coordinates are in the Gaussian standard orientation (input orientation with `NoSymm`).
- **Magnetic transition dipole moments** (optional) – dashed arrows for m, with the angle θ(μ,m), |μ| and |m| in cgs units, and the rotatory strengths R(length) and R(velocity) from the output. With M the vector printed by Gaussian, m = −M/2 (a.u.), so that R(length) = |μ||m|cosθ. Electric and magnetic arrows have separate scales. m and R(length) depend on the choice of origin.
- **CD spectrum and g values** (optional) – Δε from the rotatory strengths (velocity or length gauge), with the same band shape and FWHM as the UV-Vis spectrum (R = 22.97×10⁻⁴⁰ ∫Δε/ν dν); R and the dissymmetry factor g = 4R/(|μ|² + |m|²) in the transition table; CD figure (PNG / SVG) and data (CSV, including g = Δε/ε). Signs refer to the calculated enantiomer.
- **Symmetry label check** – Gaussian may print a wrong symmetry label (e.g. `E` for a non-degenerate state) for excitations between degenerate orbitals. Labels are re-derived from the orbital labels and energies, the configuration coefficients and the directions of the transition moments, all from the log, and shown next to the printed ones. Supported point groups: Cnv, Dn, Dnh, Dnd (n = 3–6); otherwise only degeneracy mismatches are flagged. The printed label is always kept. Limitations: tested with real output for D4 and D4d (closed shell) only; the labels of non-degenerate orbitals printed by Gaussian are assumed to be correct; two different states that happen to have the same energy (within 0.0005 eV) and f may be taken for a degenerate pair; B1 and B2 follow Gaussian's choice of axes. Please check the result before publication.
- **Download** – transition table (CSV, with selectable columns: basic data, R and g, transition-moment magnitudes, angle and components), spectrum figure (PNG / SVG), spectrum data (CSV).
- **Languages** – Japanese and English.
- Optimization or multi-step jobs: each block of excited states is detected and can be selected (the last block is shown by default). Open-shell (UKS) output is supported.

### Calculation notes

- Contribution (%) = 2c² × 100 for closed-shell and c² × 100 for open-shell, where c is the CI coefficient printed by Gaussian. Only excitation (`->`) amplitudes are used; de-excitation (`<-`) amplitudes are ignored, so the sum can exceed 100 % for non-TDA calculations. Gaussian prints only coefficients above its own threshold.
- Energies in cm⁻¹ are obtained from the eV values printed by Gaussian (1 eV = 8065.54 cm⁻¹) and the wavelength from the wavenumber, so they can differ slightly from the nm value printed in the output.
- Gaussian band: ε(ν̃) = Σᵢ 1.3062974×10⁸ · fᵢ / σ · exp[−((ν̃ − ν̃ᵢ)/σ)²], σ = FWHM / (2√ln 2) (cm⁻¹), in M⁻¹ cm⁻¹. The Lorentzian band uses the same integrated intensity.

### Not supported yet

- ORCA output (planned)
- Gaussian output other than TD-DFT / CIS excited states

### Tested with

Gaussian 16 TD-DFT output, closed shell (RB3LYP) and open shell (UCAM-B3LYP, doublet and triplet, `td=(full)`, SCRF, `genecp`). Frequency-job information has been checked only with synthetic data – feedback with real outputs is welcome.

### Versioning

[Semantic Versioning](https://semver.org/). The version is shown at the bottom of the page, and changes are listed in [CHANGELOG.md](CHANGELOG.md). Each release is tagged `vX.Y.Z`.

### License

MIT – see [LICENSE](LICENSE).

---

## 日本語

Gaussian の TDDFT 計算の出力ファイル（`.out` / `.log`）を読み込み、GaussSum のように遷移テーブルと UV-Vis スペクトルを表示するブラウザ用ツールです。`index.html` 1 ファイルだけで動作し、サーバーや外部ライブラリは不要です。

**ファイルは外部に送信されません**。処理はすべてブラウザ内で行われます。

### 使い方

1. [公開ページ](https://ken1yama.github.io/tddft-spectrum-viewer/)を開きます。インストールもダウンロードも不要です。（`index.html` を保存して手元で開くことも、静的な Web サーバーに置くこともできます。）
2. Gaussian の出力ファイルをページにドロップするか、ボタンで選択します。
3. スペクトルを調整し、必要なものをダウンロードします。

### 機能

- **遷移テーブル**: エネルギー（cm⁻¹、eV）、波長、振動子強度、対称性、主要・副寄与の軌道（`H-1->LUMO (42%)` 形式）。主要寄与のしきい値は変更できます（初期値 10 %）。
- **計算の詳細**: ルート行、汎関数、基底関数、溶媒モデル、電荷、多重度、分子式、点群、基底関数の数、電子数と HOMO 番号、SCF と TD のエネルギー。あれば、ZPE、エンタルピー、ギブズエネルギー、虚振動数、最適化の収束、終了状態、経過時間も表示します。
- **スペクトル**: ガウス型またはローレンツ型。横軸は nm、eV、10³ cm⁻¹ から選択。左端・右端、FWHM（cm⁻¹ または eV）、横軸の反転、ε と振動子強度の縦軸最大値、図の幅・高さ・フォントサイズを設定できます。ファイルを読み込むたびに範囲を自動調整します。
- **遷移双極子モーメント**: 回転できる分子の 3D 表示に、選んだ状態の矢印を重ねます（縮退した状態は同時に表示）。成分と大きさ（a.u.、Debye）の表示と PNG 保存ができます。矢印の長さは |μ| に比例し、向き（符号）は任意です。矢印の色・長さ・太さは変更できます。座標系は Gaussian の Standard orientation（`NoSymm` では Input orientation）です。
- **磁気遷移双極子モーメント**（オプション）: m を破線の矢印で表示し、なす角 θ(μ,m)、cgs 単位の |μ| と |m|、出力の旋光強度 R(length)、R(velocity) を示します。Gaussian の出力ベクトルを M とすると m = −M/2 (a.u.) で、R(length) = |μ||m|cosθ となります。電気と磁気の矢印は縮尺が別です。m と R(length) は原点の取り方に依存します。
- **CD スペクトルと g 値**（オプション）: 旋光強度（velocity または length）から Δε を計算し、UV-Vis と同じピーク形状・FWHM で表示します（R = 22.97×10⁻⁴⁰ ∫Δε/ν dν）。遷移テーブルに R と異方性因子 g = 4R/(|μ|² + |m|²) を表示し、CD の図（PNG / SVG）と数値（CSV、g = Δε/ε を含む）を保存できます。符号は計算した構造（エナンチオマー）に対する値です。
- **対称性記号の確認**: Gaussian は、縮重した軌道どうしの励起で、誤った記号（非縮重の状態に `E` など）を印字することがあります。ログにある軌道の記号とエネルギー、配置の係数、遷移モーメントの向きから判定し直し、印字された記号と並べて表示します。対象の点群は Cnv、Dn、Dnh、Dnd（n = 3〜6）で、それ以外では縮重度の食い違いだけを示します。印字された記号は必ず残します。制限: 実際の出力で試したのは D4 と D4d の閉殻系だけです。非縮重の軌道の記号は、Gaussian の印字が正しいことを前提にしています。別々の状態のエネルギー（差 0.0005 eV 以内）と f が偶然そろうと、縮重した対とみなすことがあります。B1 と B2 は Gaussian の軸の取り方に従います。論文に使う前にご確認ください。
- **ダウンロード**: 遷移テーブル（CSV。基本の項目、R と g、遷移モーメントの大きさ・角度・成分から出力する列を選択）、スペクトル図（PNG / SVG）、スペクトルの数値（CSV）。
- **表示言語**: 日本語と英語。
- 構造最適化など複数ステップのジョブでは、励起状態のブロックごとに検出して選択できます（初期表示は最後のブロック）。開殻（UKS）の出力にも対応しています。

### 計算についての注意

- 寄与率（%）は、閉殻では 2c² × 100、開殻では c² × 100 です（c は Gaussian が出力する CI 係数）。励起（`->`）の成分だけを使い、脱励起（`<-`）の成分は無視します。そのため、非 TDA の計算では合計が 100 % を超えることがあります。Gaussian は、自身のしきい値以上の係数だけを出力します。
- cm⁻¹ のエネルギーは、Gaussian が出力する eV の値から求め（1 eV = 8065.54 cm⁻¹）、波長はその波数から計算します。そのため、出力ファイルに書かれた nm の値と、わずかに異なることがあります。
- ガウス型のバンドは、ε(ν̃) = Σᵢ 1.3062974×10⁸ · fᵢ / σ · exp[−((ν̃ − ν̃ᵢ)/σ)²]、σ = FWHM / (2√ln 2)（cm⁻¹）で、単位は M⁻¹ cm⁻¹ です。ローレンツ型は、同じ積分強度で計算します。

### 未対応

- ORCA の出力（対応予定）
- TD-DFT / CIS の励起状態以外の Gaussian 出力

### 動作確認

Gaussian 16 の TD-DFT 出力で、閉殻（RB3LYP）と開殻（UCAM-B3LYP、二重項・三重項、`td=(full)`、SCRF、`genecp`）を確認しています。振動計算に関する情報の表示は、人工的なデータでのみ確認しています。実際の出力でうまく動かない場合は、ぜひ教えてください。

### バージョン管理

[セマンティック バージョニング](https://semver.org/lang/ja/)に従います。バージョンはページの最下部に表示され、変更点は [CHANGELOG.md](CHANGELOG.md) にまとめます。リリースごとに `vX.Y.Z` のタグを付けます。

### ライセンス

MIT。詳細は [LICENSE](LICENSE) を参照してください。
