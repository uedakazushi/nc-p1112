# nc-p1112 現行研究ノート
2026-12-14 / v1.2

## indexed 形式
V_i=A_{i,i+1} (dim n)、重い原始生成元 w_i∈A_{i,i+2}。B は純 jump1 部分。b∈B_{i+2,j} に対し w_i b=σ_i(b)w_{j-2}+δ_i(b)。ここでσ:B(2)→Bは可逆、δ_i(b)∈B_{i,j}。積の整合条件は σ_i(bc)=σ_i(b)σ_{j-2}(c)、δ_i(bc)=σ_i(b)δ_{j-2}(c)+δ_i(b)c。交換式とPBW直和は別条件。

## 二列解消と障害
AS次元d=n+1、最高jumpℓ=n+2なら、単純S_iの最小解消の第p項は終点i+p,i+p+1のみ。純jump1矢印を消した Q=A/(V) はjump2の自由道代数。Tor(S_i,Q)を計算する微分はwM_{p,i}のブロックだけとなる。Torに自由Q因子が残らなければ各Mは可逆、p=2の交換関係、p=3の関係保存に進める。ただし無限頂点で各列のTorが有限というだけでは全体の有限支持は保証しない。第三微分・PBW・AS降下は現段階で未完成。

## 外部入力　重み零環として得られる indexed 部分族

出典は [as-decidability v0.82 の重み零環](https://github.com/uedakazushi/as-decidability/blob/9bcb0fc4ec7ff5fe3acbec4e8e6d152304e670d3/papers/sections/weight-zero-reduction.tex) の wzr-main、wzr-reconstruct、wzr-normal、式 wzr-G と[端の双対関係](https://github.com/uedakazushi/as-decidability/blob/9bcb0fc4ec7ff5fe3acbec4e8e6d152304e670d3/papers/sections/weight-end-descent.tex) の wed-dual-relations。以下はこの構成から得られる環に限った混合ブロックの計算である。

共通有限周期の二次二項係数型 Frobenius 代数 $E$ が重み $(-1,0,1)$、重複度 $(1,n,1)$ の昇順基底と wed-indexed-setup の可逆な移動を持ち、Koszul であるとする。$A=E^!$ の重み零環を添字に戻して $\mathcal A$ とする。出典の内部次数が本研究の jump であり、重みは別の次数である。$V_i=Y_i^*$、$w_i=Z_i X_{i+1}$ とする。出典の中央因子を $D$ とし、$z_i x_{i+1}=a_i x_i z_{i+1}+q_i$ の補正の $D$ での像を $\bar q_i$ と書く。

1. $\mathcal A$ の AS 次元は $n+1$、最高 jump は $n+2$、各行の級数は $(1-v)^{-n}(1-v^2)^{-1}$。$w_i$ が原始生成元であるための必要十分条件は $\bar q_i=0$。実際、$V_i V_{i+1}$ と $w_i$ の間の関係は $u+u(q_i)w_i$（$u$ は中央二次関係空間の直交補）に尽くされる。出典の移動 $\alpha$ は全頂点を巡回するため、原始性は一か所で調べれば足りる。非零補正の場合は同じ級数でも本研究の仮定から外れる。
2. 原始の場合、wzr-G の二列はホモロジー次数 $p$ でそれぞれ $D_{i,i+p}^\vee$ と $(D_{i,i+p-1}z_{i+p-1})^\vee$ が生成する。第一列から前段第二列への定数成分は $d z x=d\bar q$ の双対なので零、従ってこれは最小分解である。第二列から前段第一列には $d\mapsto dz$ の双対と $ZX=w$ が現れる。同じ列の微分は一次係数であり、$\mathcal Q=\mathcal A/(V)$ で消える。よって第二列から前段第一列への $M_{p,i}$ は対応基底でサイズ $\binom n{p-1}$ の単位行列となる。$\mathcal Q$ は jump 二の自由道代数なので各対の核は零、余核は生成頂点の単純加群である。これで全 $p$ の Tor の有限支持が従う。
3. 純文字の関係は $D^!$ の二次関係そのものとなる。$D$ は他色を零にする商であり、先頭切断の階数を仮定すれば出典の [wqr-finite](https://github.com/uedakazushi/as-decidability/blob/9bcb0fc4ec7ff5fe3acbec4e8e6d152304e670d3/papers/sections/weight-quotient-recognition.tex) によって Koszul である。ここでは階数仮定を使わない証明も与える。$\bar q=0$ なので $xE$ は両側イデアルであり、$M=E/xE$ は代数である。$M$ は右 $E$ 上で左 $x$ 乗法による線型分解を持つ。$S$ を折畳みの次数零環とすると、環変換スペクトル系列 $\operatorname{Tor}^M_a(S,\operatorname{Tor}^E_b(M,S))$ の内側は内部次数 $b$ に集中し、$M_+$ は零作用する。$M$ に初回非対角成分 $(a,j)$ があれば、$(a,0)$ から出る第 $r$ 微分の標的は $M$ の Tor の次数 $(a-r,j-r+1)$ を使い、これはより小さい内部次数の非対角なので零である。入る微分もなく、$E$ の Koszul 性に矛盾する。従って $M$ は Koszul であり、重み零部分 $D$ は非負重みの射影による代数レトラクトなので Koszul である。$D$ の最高次対合は $x a b z$ の最高係数で与えられる。$x a$ と対をなす逆重みの成分が $b z$ で尽くされるので完全である。従って $\mathcal B=D^!$ は二項係数型 AS 正則である。実際 $\mathcal A/(w)=D^!$ への商は純文字で分裂する。wzr-normal で $w$ は非零因子、wzr-shift の $\beta\alpha$ は純文字を保つ。従って $\sigma=\beta\alpha$、$\delta=0$ であり、交換式で張った表示を $w$ の最低冪から商と単射性で検査すれば PBW 直和を得る。

固定出典の左右、頂点、次数、二列の微分を照合した。Noether 性と一周期表示は使わない。この部分族の構成仮定が一般の indexed 入力で成立するとは示していない。特に非零の導分を持つ交換式は残る。

## 周期折畳
L周期性の選択と、L頂点折畳の左noetherian性・有限大域次元があれば、折畳Qが有限生成でTorを有限生成射影から計算できる。AS最高jumpだけからこの条件が出るかは未確認。局所行 Hilbert の式 H_i^A=H_i^B/(1-t²) はPBW後なら成立するが、各行のH_i^B=(1-t)^{-n}は自動と扱わない。

## 別研究と文献
nc-p1123 主論文 genidx:lem:one-heavy-as は語長二次性と基礎AS性が必要。本研究の δ(V) は語長3なので直接は適用範囲外。Presotto–Van den Bergh, Noncommutative versions of some classical birational transformations, J. Noncommut. Geom. 10 (2016), 221–244, DOI 10.4171/JNCG/232, §2 は indexed AS regular の定義比較用。新規性・一致範囲の最終確認は未実施。
