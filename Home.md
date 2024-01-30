## SVG Path Arc

<table>
<tr>
<td width="480"><img src="https://github.com/maryco/ikitell-front/assets/4288722/7568e7b6-5a7e-4c19-9eab-f92db19a68bb" alt="Arc" width="480" /></td>
<td>
<details>
<summary>Sample code</summary>
<pre lang="typescript" style="white-space: -moz-pre-wrap;">
const makePathArc = (arcAngle: number): string => {
  const radian = (arcAngle * Math.PI) / 180
  const startX = centerX + Math.cos(radian) * pieRadius
  const startY = centerY + Math.sin(radian) * pieRadius
<br>
  const endX = centerX
  const endY = centerY - pieRadius
<br>
  // NOTE: 円弧の長・短どちらを使用するか
  const applyLargeArc = arcAngle >= 90 && arcAngle <= 270 ? 0 : 1
<br>
  // M 始点x 始点y A(A:終点は絶対座標 a:相対座標) x軸半径 y軸半径 0(傾き？) (上記) 1(時計回り) 終点x 終点y
  return `M ${startX} ${startY} A ${pieRadius} ${pieRadius} 0 ${applyLargeArc} 1 ${endX} ${endY}`
}
</pre>
</details>
</td>
</tr>
</table>

- 参考: [svg要素の基本的な使い方まとめ > 円弧の描画](http://defghi1977.html.xdomain.jp/tech/svgMemo/svgMemo_03.htm)
