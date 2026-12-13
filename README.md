<a href="https://takuto-yamamoto.github.io/homepage/">
  <img src="https://raw.githubusercontent.com/takuto-yamamoto/homepage/main/assets/og.jpg" alt="山本卓立のポートフォリオサイト。夜の机を three.js で組み立てた3D画面" width="100%">
</a>

# 山本 卓立 — 会計 × AI × 統計

早稲田大学大学院 会計研究科で管理会計を研究しています。LLMエージェントに仮想の組織を動かしてもらい、評価制度や予算の仕組みが意思決定をどう変えるかを調べています。研究や毎日の生活で必要になった道具も、自分で作って公開しています。

*Graduate student at Waseda University's Graduate School of Accountancy. I run experiments with LLM agents to study how management-accounting mechanisms shape decisions, and build the tools I need along the way.*

**[ポートフォリオサイトを見る →](https://takuto-yamamoto.github.io/homepage/)**

## 研究 / Research

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/takuto-yamamoto/budget-slack-llm"><img src="https://raw.githubusercontent.com/takuto-yamamoto/budget-slack-llm/main/figures/slack_by_condition.png" alt="評価制度ごとの予算の上乗せを示す散布図"></a>
<h3><a href="https://github.com/takuto-yamamoto/budget-slack-llm">AI店長は予算を水増しするか</a></h3>
<p>3つの評価制度で、LLMの店長が原価予算をどれだけ上乗せするかを測った事前登録型の実験。</p>
<p><b>予算達成で賞与が出ると上乗せが生まれ、予測の正確さで評価すると上乗せの中央値は0円になった。</b></p>
<p><code>Python</code> <code>Ollama</code> <code>Gemma 4 E4B</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/takuto-yamamoto/cafe-llm-pricing"><img src="https://raw.githubusercontent.com/takuto-yamamoto/cafe-llm-pricing/main/docs/images/price_trajectories.png" alt="20日間の価格の推移を示すグラフ"></a>
<h3><a href="https://github.com/takuto-yamamoto/cafe-llm-pricing">AI店長は正解の価格にたどり着けるか</a></h3>
<p>3Dの仮想カフェをLLMの店長と副店長に任せ、利益が最大になる価格にどこまで近づくかを測った実験。</p>
<p><b>2人の性格設定を入れ替えるだけで、達成できた利益は最大値の84%から44%に変わった。</b></p>
<p><code>Unity</code> <code>C#</code> <code>Ollama</code> <code>Gemma 4 E4B</code></p>
</td>
</tr>
</table>

## 分析・研究のツール / Tools

| | できること | 技術 |
|---|---|---|
| **[PLaMo 論文翻訳](https://github.com/takuto-yamamoto/plamo-portfolio)** | 英語論文のPDFを、レイアウトを保ったまま日本語にする。翻訳は手元のLLMだけで完結 | JavaScript, pdf.js, Ollama |
| **[因果推論支援ツール](https://github.com/takuto-yamamoto/causal-inference-tool)** | 相関で絞った候補の因果の向きをLLMが推定し、迷うものは人間の判断に回して因果グラフに描く | Python, pandas, pyvis |
| **[DCF感応度分析](https://github.com/takuto-yamamoto/dcf-sensitivity-analysis)** | 割引率と成長率を動かすと、企業価値がその場で再計算される（[試す](https://takuto-yamamoto.github.io/dcf-sensitivity-analysis/)） | JavaScript, SVG |

## 毎日使うアプリ / Apps

どれもインストールなしで、ブラウザからすぐ使えます。

| | できること | コード |
|---|---|---|
| **[復習マネージャー](https://takuto-yamamoto.github.io/review.log/)** | 復習のタイミング、学習計画、ToDoをまとめて管理。複数の端末で同期できる | [GitHub](https://github.com/takuto-yamamoto/review.log) |
| **[単語カード](https://takuto-yamamoto.github.io/flashcard/)** | オフラインでも使える単語カード | [GitHub](https://github.com/takuto-yamamoto/flashcard) |
| **[ねむり帳](https://takuto-yamamoto.github.io/sleep/)** | 睡眠時間と睡眠負債の移り変わりを記録 | [GitHub](https://github.com/takuto-yamamoto/sleep) |
| **[PDF分割ツール](https://takuto-yamamoto.github.io/PDF-Splitter/)** | 容量や文字数の上限でPDFを分割。ファイルは外部に送信されない | [GitHub](https://github.com/takuto-yamamoto/PDF-Splitter) |

## いま / Now

- LLMエージェントによる組織シミュレーションと管理会計の共同研究
- 因果推論と機械学習を使った、管理会計の実証分析
- USCPA・G検定の学習（統計検定2級 取得済み）

連絡先は[ポートフォリオサイト](https://takuto-yamamoto.github.io/homepage/)の Contact にあります。
