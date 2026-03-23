# GROMACS MD 実行（テスト実行版）

対象：

* PDB構造をテンプレートにMDを行う
* 水・イオン追加
* minimization → NVT → NPT → production MD
* trajectoryのPBC補正

---

# 0. 事前準備

## GROMACS 実行ファイルを指定

```bash
gmx="/home/minami/md/gromacs/2023.2/bin/gmx"
```

### 何をしている？

* GROMACS の実行コマンドを変数に保存
* 以降 `$gmx` と書くだけで実行できる（＄を忘れない！）
* 私の実行環境では `gmx` とするとlinuxbrewのgmxが呼び出される（他ではそっちも使っている）のでこの宣言を最初にしている

# 1. 作業ディレクトリ作成

```bash
mkdir rec01_0
cd rec01_0
```

### 何をしている？

* test用ディレクトリを作成
* 以降のファイルをここに出力する

# 2. PDBから水を削除

```bash
grep -v HOH ../rec01.pdb > rec01_clean.pdb
```

### 目的

* 元PDBに含まれる結晶水などを削除
* AlphaFoldベースのテンプレート構造など、元PDBに水が含まれなければ省略してもよい

### 結果

* `rec01_clean.pdb` が作成される

# 3. 力場付与（pdb2gmx）

```bash
$gmx pdb2gmx -f rec01_clean.pdb -o rec01_processed.gro -water spce -ignh
```

### 何をしている？

* 力場（force field）を選択
* RNAやDNAとの複合体であれば、核酸に適した力場「6」を選ぶ（`6: AMBER99SB-ILDN protein, nucleic AMBER94 (Lindorff-Larsen et al., Proteins 78, 1950-58, 2010)`）
* MD用の構造とトポロジーを生成

### 主な出力

* `rec01_processed.gro`
* `topol.top`

# 4. シミュレーションボックス作成

```bash
$gmx editconf -f rec01_processed.gro -o rec01_newbox.gro -c -d 1.0 -bt cubic
```

### 何をしている？

* 分子を箱に配置
* 周囲に 1.0 nm の余白を作る

# 5. 水分子を追加（溶媒化）

```bash
$gmx solvate -cp rec01_newbox.gro -cs spc216.gro -o rec01_solv.gro -p topol.top
```

### 何をしている？

* 箱の中を水で満たす
* `topol.top` の水分子数が更新される

# 6. イオン追加準備

```bash
$gmx grompp -f ../ions.mdp -c rec01_solv.gro -p topol.top -o ions.tpr
```

### 何をしている？

* イオン追加用の入力ファイル作成

# 7. イオン追加

```bash
$gmx genion -s ions.tpr -o rec01_solv_ions.gro -p topol.top -pname NA -nname CL -conc 0.15 -neutral
```

### 何をしている？

* 水分子の一部を Na⁺ / Cl⁻ に置換するため、SOL（水）グループ（手元の環境では「14」）を選ぶ
* 0.15 M 塩濃度に調整
* 系を電気的に中性化

# 8. エネルギー最小化（Minimization）

## 入力作成

```bash
$gmx grompp -f ../minim.mdp -c rec01_solv_ions.gro -p topol.top -o em.tpr
```

## 実行

```bash
$gmx mdrun -v -deffnm em -nb gpu -ntmpi 1
```

### 目的

* 原子同士の衝突を解消
* 不安定構造を修正

## 確認

```bash
$gmx energy -f em.edr -o potential.xvg
```

### 選択
* 10（Potential）と 0 を選択
* `potential.xvg` が出力される
* ポテンシャルエネルギーが安定に収束していることを確認

# 9. NVT 平衡化（温度調整）

## 入力作成

```bash
$gmx grompp -f ../nvt.mdp -c em.gro -r em.gro -p topol.top -o nvt.tpr
```

## 実行

```bash
$gmx mdrun -deffnm nvt -nb gpu -ntmpi 1
```

### 目的

* 温度を安定させる

## 確認

```bash
$gmx energy -f nvt.edr -o temperature.xvg
```

### 選択
* 16（Temperature）と 0 を選択
* `temperature.xvg` が出力される
* 系の温度が300 Kで安定化していることを確認

# 10. NPT 平衡化（圧力調整）

## 入力作成

```bash
$gmx grompp -f ../npt.mdp -c nvt.gro -r nvt.gro -t nvt.cpt -p topol.top -o npt.tpr
```

## 実行

```bash
$gmx mdrun -deffnm npt -nb gpu -ntmpi 1
```

### 目的

* 密度・体積を現実的な状態へ調整

## 確認

### 圧力

```bash
$gmx energy -f npt.edr -o pressure.xvg
```

* 18（Pressure）と 0 を選択
* `pressure.xvg` が出力される
* 圧力は変動しがち

### 密度

```bash
$gmx energy -f npt.edr -o density.xvg
```

* 24（Density）と 0 を選択
* `density.xvg` が出力される
* 密度も安定することを確認

# 11. Production MD（本番計算）

## 入力作成

```bash
$gmx grompp -f ../md_test.mdp -c npt.gro -t npt.cpt -p topol.top -o rec01_0.tpr
```
* `md_test.mdp`はテスト用の設定ファイルのため、100 psのMDを実行する設定にしている。

## 実行

```bash
$gmx mdrun -deffnm rec01_0 -nb gpu -ntmpi 1
```

### 出力（主なもの）

* `rec01_0.xtc`（trajectory）
* `rec01_0.gro`（最終構造）

# 12. Trajectory PBC補正（nojump）

```bash
echo "0" | $gmx trjconv -s rec01_0.tpr -f rec01_0.xtc -o rec01_0_nojump.xtc -pbc nojump
```

### 目的

* 分子が箱を飛び越えて見える問題を修正

# 13. Trajectory 整形（center + compact）

```bash
echo -e "1\n0" | $gmx trjconv -s rec01_0.tpr -f rec01_0_nojump.xtc -o rec01_0_noPBC.xtc -center -pbc mol -ur compact
```

### 目的

* 分子を中心へ移動
* 見やすい trajectory にする

### PyMOLで見るとき
`remove solvent or inorganic`

---

# 本番実行
* ここまでの一連の流れを一気に実行するためのテンプレートスクリプト
[run_md_production](https://github.com/minami1009/bio/blob/main/run_md_production.sh)

### ラボ内での注意
* 一度自分のPCにテンプレートスクリプトをダウンロードし、名前を変えてLinuxにコピーし戻す
* 力場選択、イオン上書き対象など、適宜テスト実行の環境に沿って変更する

---

# gmx_MMPBSAを用いたMM/PBSA解析
[こちらのサイト](https://zenn.dev/labcode/articles/d3d109d8a7cd0e)を参照
### MM/PBSA (Molecular Mechanics - Poisson-Boltzmann Surface Area) とは
* 分子の結合自由エネルギーを計算する方法
* 溶媒モデルとしてPBモデルを使用
* 同様の計算を行うMM/GBSAに比べて正確な反面、計算が重く時間がかかる

## 計算実行
### conda環境に入る
* 環境構築は上記リンク先の方法で導入済み
`conda activate gmxMMPBSA`

### 実行
* 3回実行しているとする
* mmpbsa.in（実行用の設定ファイル）は適切に書き換える
* index.ndxは`gmx make_ndx`でつくっておき、そこで指定された番号をreceptor/ligandの順に `-cg` で指定する（例 `-cg 1 12`）

```
files=("[ここにファイル名を入力]")

for fname in "${files[@]}"; do
  for i in 1 2 3; do
    workdir="${fname}_${i}"

    cd "$workdir" || exit 1

    mpirun -np 8 gmx_MMPBSA \
      -O \
      -ct "${workdir}_noPBC.xtc" \
      -cs "${workdir}.tpr" \
      -ci index.ndx \
      -i ../mmpbsa.in \
      -cg x y \
      -cp topol.top

    echo "[DONE] ${workdir}."
    cd ..
  done
done
```
