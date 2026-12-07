---
title: 四维空间（十六）：各种高维图形记号
index_img: /img/notation06.png
date: 2026-12-01 00:19:08
tags:
  - 四维
  - 五维
  - 几何
  - 数学
categories: 四维空间系列
excerpt: 高维几何图形相当丰富，有很多可以通过符号来系统化描述，让我们以各种系统记号为线索来深入了解它们，甚至尝试理解一些五维几何图形。
---

<!--en title: Various Shape Notations -->
高维几何图形相当丰富，有很多可以通过符号来系统化描述，让我们以各种系统记号为线索来深入了解它们，甚至尝试理解一些五维几何图形。
## Wythoff反射构造
三维正多面体有5种、四维正多胞体有6种，基于它们还有各种截角、截半、大小斜方等其他变形体。数学家们是怎么知道并构造它们的呢？答案是一种叫**Wythoff反射构造**的像万花筒一样的东西。比如下图右边的六边形地砖就可以由随便某个小三角形的边作为三面镜子反射得到，而正多面体可看作球面上的镶嵌（下图左边是正十二面体），其基本区域则是个球面上随便某个小三角形的边反射得到。我之前在[《四维计算机图形学：建模篇》](/archives/mesh4d/#正多胞体及其衍生物生成)<!--注意对应en的链接是/archives/mesh4d/#Generation-of-Regular-Polytopes-and-Their-Derivatives-->中仅从算法角度提到了如何构造相关的多胞体数据，下面来从数学角度再理解它们。![球面镶嵌（正多面体）和平面镶嵌（正多边形密铺），图片拼接自维基百科](/img/notation03.png)
### 正多胞体系列
正多面体的顶点在基本区域中的位置都在基本三角形的某个锐角顶点处，棱心对应直角顶点，面心对应另一个锐角顶点。虽然这些东西有点复杂，但正多胞体的Schläfli符号本身很简单，你不懂怎样反射也能理解它：
- 线段用符号{}表示，正n边形用符号{n}表示，如：{3}正三角形、{4}正方形等等；
- 三维正多面体用{p,q}表示，其中面的形状是{p}，顶点图的形状是{q}，即如果把该顶点截掉，会砍出一个{q}形状的截面，直观说就是q个面共用一个顶点，如：{3,3}正四面体、{3,4}正八面体、{4,3}正方体、{3,5}正二十面体、{5,3}正十二面体，观察可知把数字倒过来，正多面体就变成了其对偶版本；
- 四维正多胞体用{p,q,r}表示，其中二维面的形状是{p}、胞的形状是{p,q}，顶点图的形状是{q,r}，即如果把该顶点截掉，会砍出一个{q,r}形状的截胞；边图的形状是{r}，即如果把该边削掉，会削除出一个以{r}形状为底的柱形截胞，直观说就是r个胞共用一条边。如{3,3,3}正五胞体、{3,3,4}正16胞体、{4,3,3}超立方体、{3,4,3}正24胞体、{3,3,5}正600胞体、{5,3,3}正120胞体，观察可知把数字倒过来，正多胞体就变成了其对偶版本。
### Coxeter-Dykin图
最简单的Schläfli符号只能表示正多胞体或正镶嵌。可以引入截角(t)、截半(r)等运算可得到对称性稍微差点的“均匀多胞体”(Uniform polytope)。要理解这些运算还是要深入到Wythoff反射构造中：从正多边形出发，它的基本区域是个直角三角形，其余部分由反射得到。在多边形中心处的垂直方向上再加一个顶点构成四面体就得到了四维的四面体基本区域，在多面体中心处的垂直方向上再加一个顶点构成五胞体就得到了四维镶嵌或五维正多胞体的基本区域……虽然听起来复杂，但其实我们只要知道了这些基本区域边界上所以反射面两两之间的夹角，整个生成的图形的对称性就确定了。

Coxeter-Dykin图就是记录这些夹角的很方便的记号：用一个实心原点表示反射面，要想得到有限的图形，则两反射面的夹角一定要是180度的整数分之一，因此我们直接用这个整数记录夹角，并把整数标在两点连线上。我们约定：
1、90°（即整数2）可省略连线；
2、60°（即整数3）可只连线但省略数字；
这就是Coxeter-Dykin图的核心规则。根据三角形的内角和跟180°的关系，它可以表示球面、平面、[二维双曲空间](/archives/escher1/)中的三角形，例如：![几个直角三角形ABC对应的Coxeter-Dykin图](/img/notation03.svg)有了基本区域还不够，我们必须指明几何体的顶点在基本区域中的位置，因为初始位置不同，最终得到的图形也不同。具体来说，如果有$n$个反射面，则可根据它在不在某个反射面上分成$2^n-1$种情况，减1是排除掉同时在所有反射面上的无效情况。我们把没过顶点的反射面用圆圈标出来，这样就能一眼看出顶点到底能参与哪些反射。过顶点的反射面对于构造多胞体是没用的，所以我们也称哪些没过顶点的反射面为“激活”的。比如正多面体的顶点在直角三角形的某个锐角处，意味着它的对边位置的反射面是激活的，所以只有位于端点处的反射面被画圈激活。在这个规则下所有n维正多胞体{$a_1$,$a_2$,...,$a_n$}的Coxeter-Dykin图就是一条标有$a_1$,$a_2$,...,$a_n$的直线，且激活点在最左边。![n维正多胞体{$a_1$,$a_2$,...,$a_n$}的Coxeter-Dykin图](/img/notation05.svg)
## 均匀凸多胞体
有了这些工具，下面我们就可以描述均匀凸多胞体(Uniform Convex Polytopes)了。三维的均匀多面体是所有顶点相同、所有面都是正多边形的多面体。5个正多面体当然满足，此外无穷种正棱柱和反棱柱也满足要求。其余的图形就叫做阿基米德多面体。![棱柱与反棱柱家族](/img/notation05.png)
### 13种阿基米德多面体
阿基米德多面体几乎都是靠Wythoff反射构造出来的：根据它在不在某个反射面上分成$2^3-1=7$种情况。由于对称性，三角形的两边锐角互为对偶，因此这7种情况其实只有4种不同的情况，对应截角(t)、截半(r)、大斜方截半(tr)<!--grandrhombic / cantenate-->、小斜方截半(rr) runcinate四种图形运算。每种正多面体对称性理论上都能得到4种阿基米德多面体，然而有些图形是重复的，具体情况见下图：![图片素材来自维基百科，由Hqak拼接](/img/notation02.png)上图中红框框出来的就是共计18种不同的图形，除掉5种正多面体，正好就是全部13种阿基米德多面体。**导致图形重复的主要来源有两个：一是正四面体自对偶，二是截半四面体正巧就是正八面体，所以重复计算的6个图形都集中在最下面四面体对称性中。**

注意每个基本三角形外面还单列了在大斜方截半基础上交错着删掉一半顶点得到的**扭棱(Snub)多面体**，它的Coxeter图跟大斜方截半一样是激活所有的圈，但把所有圈画成空心的，代表交错（Alternation）操作。除扭棱四面体是正二十面体这个特殊情况外，扭棱立方体和扭棱十二面体跟自己的镜像不重合，带有手性。

<div style="background-color:var(--color-EEF);"><b>[选读]关于命名的题外话：</b>大斜方截半、小斜方截半这两个名字有点复杂，这个“斜方”大概对应的是英语rhombic(菱形)的翻译，为啥又有菱形的事呢？因为正多面体截半的对偶一般都是菱形多面体，比如小斜方截半立方体是菱形十二面体的截半，由于对偶，菱形多面体跟正多面体截半体，它们两者的截半都相同，所以“小斜方截半”和“双重截半”是一样的，不过后者太拗口，只留下了rr{..}这样的Schläfli符号。至于大斜方截半，我猜测只是类似小斜方截半，硬取了个这种名字，不过它也是处于两种对偶的中间，确实有“截半”的意味。“大斜方截半某某多面体”也可以叫“截角截半某某多面体”，对应tr{..}这样的Schläfli符号。</div>

### 41种四维阿基米德多胞体
四维均匀多胞体的情况更加复杂。首先是定义上。首先要求所有顶点相同，但对每个胞的要求则有两个版本：第一种版本是严格要求是正多面体，第二种版本是仅要求是均匀多面体即可。前者条件严格的叫“半正多胞体”（Semiregular Polychora），数量很少，除掉6个正的，只多了3个（分别是截半正5胞体、截半正600胞体、扭棱正24胞体）；后者条件更宽松的才是公认的四维均匀多胞体：除掉6个正的，还有无穷多的p,q-直积形（包括了棱柱柱，即4,n-直积形）、反棱柱柱<!--直积形叫duoprism，反棱柱柱：antiprismatic prism-->，以及4种正多面体柱（超立方体算过了）、13种阿基米德多面体柱。剩下就叫四维阿基米德多胞体。跟三维情况类似，它们绝大多数直接由Wythoff反射构造。除了唯一特殊的例外：它是一种完全非Wythoff反射构造的、叫做“大反棱柱”([Grand antiprism](https://en.wikipedia.org/wiki/Grand_antiprism/)，或五边形双反棱柱)的图形，可以看作把正600胞体拿掉两个绝对垂直的环上各10个顶点共20个顶点后剩下顶点的凸包。这些被取走顶点的位置会产生反五棱柱，每个环10个，共20个，此外还有正600胞体剩下的300个正四面体胞（每个顶点多删掉了20）。[这个网站](https://nerdico36.github.io/vzome-sharing/2026/05/05/Non-Wythoffian-Catalan-Facets-19-26-10.html)展示了扭棱24胞体和大反棱柱的对偶多胞体做成骰子时的各个胞的形状。

撇开大反棱柱后还剩下40个由Wythoff反射构造的图形。下面我列出反射点的位置对应的名称，并将重复和其它非法情况用颜色标出：
1. 四维多胞体的基本区域是四面体，有四个反射面，共有$2^4-1=15$种是否激活的情况，如果该对称性下的正多胞体是自对偶的，则除了全截、过截角、扩充外，其它都会重复计算，故只有$(15-3)/2+3=9$种，这部分格子用<span style="background-color:#888">灰色</span>标出。
2. 截半正16胞体其实就是正24胞体，跟三维截半正四面体是正八面体情况差不多，这额外导致了3个重复（为什么？因为小斜方是截半的截半，大斜方是截半的截角），这部分格子用<span style="background-color:#88f">蓝色</span>标出。
3. 此外扭棱勉强还是能算作Wythoff反射构造的东西，但到四维只剩下扭棱24胞体一种满足均匀多胞体条件了,它也是半正多胞体，其它扭棱多胞体则不再能做到扭出来的所有边等长，这部分用<span style="background-color:#f88">红色</span>标出。[polytopewiki上说](https://polytope.miraheze.org/wiki/Snub_tesseract)扭棱超立方体长短边之比最好的情况都是1:1.25002。
4. 除掉6个正多胞体(这部分格子用<span style="background-color:#8f8">绿色</span>标出)，我们最终得到了$9+15+9+15-3-6+1=40$个没有颜色的格子，对应40个四维阿基米德多胞体。

<style>
.coxeter-table{
    overflow-x: scroll;
    scrollbar-width:none;
    margin:0px;
    padding:0px;
}
#coxeter-table .coxeter-diagram { color: #000; }
html[data-user-color-scheme="dark"] #coxeter-table .coxeter-diagram { color: #fff; }
</style>
<div class="coxeter-table"><table id="coxeter-table">
  <thead>
    <tr><th>对称性</th><th style="min-width:100px">名称</th><th>333</th><th>433</th><th>343</th><th>533</th></tr>
  </thead>
  <tbody>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H32 M32 16H56 M56 16H80" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>原图形</td><td style="background-color:#8f8">5</td><td style="background-color:#8f8">8</td><td style="background-color:#8f8">24</td><td style="background-color:#8f8">120</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M8 16H27.5 M36.5 16H56 M56 16H80" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>截半</td><td>5</td><td>8</td><td>24</td><td>120</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M8 16H32 M32 16H51.5 M60.5 16H80" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>截半*</td><td style="background-color:#888">5</td><td style="background-color:#88f">16(24)</td><td style="background-color:#888">24</td><td>600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M8 16H32 M32 16H56 M56 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>原图形*</td><td style="background-color:#888">5</td><td style="background-color:#8f8">16</td><td style="background-color:#888">24</td><td style="background-color:#8f8">600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H27.5 M36.5 16H56 M56 16H80" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>截角</td><td>5</td><td>8</td><td>24</td><td>120</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H32 M32 16H51.5 M60.5 16H80" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>小斜方截半</td><td>5</td><td>8</td><td>24</td><td>120</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H32 M32 16H56 M56 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>扩充</td><td>5</td><td>8-16</td><td>24</td><td>120-600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M8 16H27.5 M36.5 16H51.5 M60.5 16H80" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>过截角</td><td>5</td><td>8-16</td><td>24</td><td>120-600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M8 16H27.5 M36.5 16H56 M56 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>小斜方截半*</td><td style="background-color:#888">5</td><td style="background-color:#88f">16(r24)</td><td style="background-color:#888">24</td><td>600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M8 16H32 M32 16H51.5 M60.5 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>截角*</td><td style="background-color:#888">5</td><td>16</td><td style="background-color:#888">24</td><td>600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H27.5 M36.5 16H51.5 M60.5 16H80" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>大斜方截半</td><td>5</td><td>8</td><td>24</td><td>120</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H27.5 M36.5 16H56 M56 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>扩充截角</td><td>5</td><td>8</td><td>24</td><td>120</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H32 M32 16H51.5 M60.5 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>扩充截角*</td><td style="background-color:#888">5</td><td>16</td><td style="background-color:#888">24</td><td>600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M8 16H27.5 M36.5 16H51.5 M60.5 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>大斜方截半*</td><td style="background-color:#888">5</td><td style="background-color:#88f">16(t24)</td><td style="background-color:#888">24</td><td>600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H27.5 M36.5 16H51.5 M60.5 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="8" cy="16" r="2.25" fill="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="2.25" fill="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="2.25" fill="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="2.25" fill="currentColor"/></svg></th><td>全截</td><td>5</td><td>8-16</td><td>24</td><td>120-600</td></tr>
    <tr><th><svg class="coxeter-diagram" xmlns="http://www.w3.org/2000/svg" width="90" height="24" viewBox="0 0 88 24"><path d="M12.5 16H27.5 M36.5 16H51.5 M60.5 16H75.5" stroke="currentColor"/><g font-size="8" text-anchor="middle" fill="currentColor"><text x="20" y="8">p</text><text x="44" y="8">q</text><text x="68" y="8">r</text></g><circle cx="8" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="32" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="56" cy="16" r="4.5" fill="none" stroke="currentColor"/><circle cx="80" cy="16" r="4.5" fill="none" stroke="currentColor"/></svg></th><td>扭棱</td><td style="background-color:#f88">5</td><td style="background-color:#f88">8-16</td><td>24</td><td style="background-color:#f88">120-600</td></tr>
  </tbody>
</table></div>

这张表中名称列加上后面列出的数字胞体就是图形的名称。比如533列的小斜方截半*格子写的600，所以就叫“小斜方截半正600胞体”。如果写了两个数字则对应两个名称，比如433列的过截角格子里写的8-16，对应的图形可以叫过截角正八胞体（过截角超立方体）或过截角正16胞体都是可以的。其实四维均匀多胞体命名在中文里没完全规范。我在这个[《一口气看完15种四维形状》](bilibili.com/video/BV1sS4t6oEk6/)视频里（有所有533对称性的多面体！强烈推荐）还见过另一套更科学的命名：把小斜方截半、大斜方截半、扩充、扩充截角改成叫截棱、截棱角、截面、截面角，跟Coxeter的哪些反射面被激活一一对应。
<!-- ![](/img/notation02.svg) -->

这些图形过于复杂，像三维那样全部把缩略图放到四面体的对应位置上是完全看不清的，比如这个最复杂的全截120胞体单看都有点费劲：![](/img/notation04.png?size=400x)各种截角操作都会在顶点、边、面处产生新的图形，它们有什么规律呢？我本来想绘制一个表来记录各个位置上的胞的形状变化，后面发现根本没这个必要，因为Coxeter-Dykin图有非常简单的法则直接告诉我们各个位置上的形状是什么。

### Coxeter-Dykin图的性质
由于原来多胞体某个顶点上的位置的图形肯定都是由过该顶点的反射生成的，这就说明原来激活它自己的反射面不会参与生成任何形状，因此可知：**某个位置的上的形状的Coxeter-Dykin图就是把原来多胞体Coxeter-Dykin图中激活该位置的反射面的节点删除后的图形。**

来看些三维的例子：比如我想知道小斜方截半正方体在原来的正方体顶点处的形状，则我们先画出小斜方截半正方体的Coxeter-Dykin图，然后把激活正方体顶点的那个反射面删掉，剩下的图形就代表正三角形。原来正12面体棱心处是什么形状呢？还是先画出小斜方截半正12面体的Coxeter-Dykin图，然后把激活正12面体棱心的那个反射面删掉，剩下的图形不再连通，它代表着两个垂直的镜面，且都被激活，这对应着长方形，这正是小斜方截边得到的产物。![小斜方截半正方体的各个面的Coxeter-Dykin图](/img/notation06.svg?size=250x)我们看个稍微极端的情况：截角20面体的原来20面体的棱心的位置还是对应棱，用同样方法分析，我们会得到两个分离的点，但现在只有一侧点被激活，另一个孤立点可直接丢弃，说明确实是一条棱。![截角20面体的各个位置上的Coxeter-Dykin图](/img/notation07.svg?size=250x)

四维也一样：比如过截角超立方体在原来超立方体的顶点和胞心处是什么图形？答案：截角四面体和截角正八面体。![](/img/notation06.png?size=300x)如果大家想直观看这些四维图形的样子，推荐去Jenn3D（目前有免安装的网页版，[可点这里直接运行](https://shawnzhong.com/jenn3d/)）上找：在Model菜单中选择对应的对称性家族（333-family为正五胞体、334-family为超立方体/正16胞体、343-family为正24胞体、335-family为正120/600胞体）, 里面的数字1、2、3、4分别对应四面体的四个反射面，写出来的数字就表示顶点在那个面上，没写出来的才是激活的，比如1,2,3和2,3,4都对应正多胞体且互相对偶、1,4对应过截角、1,3,4对应截半等等，最后全截对应每个菜单第一个写家族名的那个。

### 镶嵌密铺系列
这套记号同样可以表示平面正多边形镶嵌和空间正多面体镶嵌（甚至双曲空间镶嵌），比如：
- {3,6}、{6,3}对应正三角形和正六边形镶嵌，而{4,4}对应正方形格子镶嵌。
- 到了三维，{4,3,4}对应正方体格子镶嵌：{4,3}是正方体胞，最右边的4说明四个正方体共用一条边。这是三维空间中唯一的正多面体镶嵌。
- 到了四维，除了最无聊的{4,3,3,4}超立方体镶嵌外，还多了两种互为对偶的镶嵌，分别为{3,3,4,3}和{3,4,3,3}，它们是正16胞体镶嵌和正24胞体镶嵌。

如何理解最后两种镶嵌？[我们很久前在讲超球最密堆积的时候](/archives/polyhedral4ds/#%E6%9C%80%E5%AF%86%E5%A0%86%E7%A7%AF%E9%97%AE%E9%A2%98)<!--注意对应en的链接是/archives/polyhedral4ds/#Densest-Packing-Problem-->提到过正24胞体，但那只是说每个格点相邻的点组成正24胞体，不代表构造出了正24胞体密铺出来的镶嵌。要构造镶嵌，可以选超球最密堆积的Voronoi图：把四维空间按照到某个超球球心最近来分成无数个区域，这样每个区域的形状就是由很多相邻球心连线的中垂胞围成的，有24个相邻超球就有24个胞，因此还是正24胞体，只是正好跟相邻球心组成的正24胞体对偶。所以超球最密堆积确实就是正24胞体镶嵌。怎么在最密堆积里构造正16胞体镶嵌呢？既然它是正24胞体镶嵌的对偶，这就说明超球最密堆积的每个空隙的形状其实就是正16胞体：正24胞体每个面是正八面体胞，它是两个正24胞体的边界，对应的两个体心跟这个正八面体就支撑起了正16胞体的中空结构。

### 半立方体家族
n维半立方体是把立方体交错着删掉一半的顶点的产物。注意**别跟截半立方体搞混了**。二维的正方形交错删掉一半的顶点对应线段，三维立方体交错删掉一半的顶点就能得到正四面体，四维超立方体交错删掉一半的顶点后得到正16胞体。五维超立方体继续这样操作会得到什么呢？我们先从三维开始分析：
- 立方体的每个面是正方形，交错删顶点时，每个正方形就被删得只剩对角线了。被删掉顶点的相邻的三个顶点被保留，像截角那样形成新的正三角形，正方体一共8个顶点，删掉四个顶点产生4个正三角形面，六个面被删成六条对角线，正好是正四面体的六条棱。
- 超立方体的每个胞是立方体，交错删顶点时，每个正方体就被删成正四面体了。被删掉顶点的相邻的四个顶点被保留，像截角那样形成新的正四面体，超立方体一共16个顶点，删掉8个顶点产生8个正四面体胞，8个立方体胞被删成8个正四面体胞，加起来一共16个正四面体胞，对应正16面体。
- 五维超立方体的每个四维面是超立方体，交错删顶点时，每个超立方体就被删成正16胞体了。被删掉顶点的相邻的5个顶点被保留，像截角那样形成新的正5胞体，五维超立方体一共32个顶点，删掉16个顶点产生16个正五胞体面，10个超立方体面被删成10个正16胞体面，其四维面出现了两种图形，它不再是正多胞体了，且也不是正多胞体自身通过截角/截半那些操作的衍生物，但它是五维空间唯一的半正多胞体，即所有四维面都是正多胞体但又不是五维正多胞体的图形。它的Wythoff反射对应的Coxeter-Dykin图很有意思，是分叉的。

![5-半立方体的Coxeter-Dykin图](/img/notation08.svg)
怎么理解这个分叉呢？我们可以来看正方体镶嵌：交错删掉正方体镶嵌中一半的顶点，被删掉的顶点位置会形成新的正八面体的体心，原来正方体的位置则变成正四面体，得到一种由正四面体和正八面体构成的空间堆砌。删掉一半顶点后导致少了一次反射的对称性，因此我们的基本区域将会被扩大，它的Coxeter-Dykin图也是分叉的：![八面体-四面体堆砌的Coxeter-Dykin图](/img/notation09.svg)所以这种减少了一般对称性的操作就会导致分叉。
五维半立方体跟其它正多胞体类似，也可以做截角、截半等操作。维基百科上说，从它的基础上可以得到8个五维均匀多胞体。我们来试着分析一下最简单的情况：它的每个顶点截角后新出现的四维胞腔是什么形状的呢？[点这里展开推导过程与答案](javascript:$('#t_d5').toggle())。

<div style="display:none;background-color:var(--color-EEF)" id="t_d5">这些顶点截角后会产生一些新的四维胞腔，其形状由顶点周围的棱的分布情况决定。由于坐标面组合下来有C52=10种，五维超立方体在一个顶点处就有10张二维正方形面。交替删顶点后变成10条棱，所以顶点图的形状一定是个有10个顶点的且顶点地位都相同的四维物体。下面再来数它的棱：五维超立方体中，C53=10个三维立方体在一个顶点处，交替删顶点后变成10个四面体，截角时，四面体会被砍成正三角形，即10个正三角形。胞数则同理是C54=5个四维腔截半得到5个正16胞体，截角时，相当于正16胞体也被截角，得到5个正八面体。目前看来这个四维图形是由5个正八面体、5个正四面体、10个正三角形、10个顶点组成的图形。由对称性它应该是四维均匀多胞体，但我们已经列出所有四维均匀多胞体列表，没有这样的图形，问题在哪呢？其实那些被截掉的顶点位置还会生成正五胞体，这些正五胞体的角也会被截得到5个正四面体。因此这个图形由5个正八面体和5个正四面体围成，它就是截半正五胞体。其实用之前提到过的Coxeter-Dykin图的性质可以把这道题瞬间秒掉：这东西的截角同样也是多激活一个相邻的圈。</div>

你可能想知道五维半立方体的对偶的Coxeter-Dykin图是怎样的。然而这东西有两种四维胞，它的对偶就有两种顶点，说明不可能只用一个初始顶点使用Wythoff构造得到。不过我们可以拆成两份，把这个对偶当成两个Wythoff构造得到图形的凸包，这类似于截半立方体的对偶——菱形12面体是立方体和正八面体的凸包：![](/img/notation10.svg?size=350x)为了更好理解它们，我刻意还加上了一个四维半立方体的对偶的例子。四维半立方体其实就是正16胞体，如果强行把它的面看成不一样分成两类来降低对称性，则它的Coxeter-Dykin图跟五维半立方体一样都是分叉的（Jenn3D里面有个Y-family就是它，不过四维构造不出不重复的新图形）
，它的对偶——四维超立方体也就有了两类交错着的顶点，各自构成一个四维半立方体。正16胞体作为四维正轴形，有更少对称性的Y形分叉的Coxeter-Dykin图，对应五维的正轴形也有更少对称性的Y形分叉的Coxeter-Dykin图，理解了这个或许对理解五维半立方体的对偶会有些帮助。



### 五维阿基米德多胞体
首先五维均匀多胞体包含所有的四维均匀多胞体柱，比如**大反棱柱柱（Grand Antiprism Prism）**和其它无穷种直积形柱等等，另外还有正多边形和三维均匀多面体的直积形。其它的非柱非直积形的图形就是五维阿基米德多胞体，目前看来它们都由五维的Wythoff构造得到，可以按5-单形、5-半立方体、5-立方体对称性分成三类：
1. 穷举五维正多胞体的Coxeter图的激活方式，可得到$2^5-1=31$种图形，这正是5-立方体/5-正轴形家族的所有均匀多胞体数，减去两个正多胞体，得到29个五维阿基米德多胞体。
2. 然后对于五维单形它是自对偶的，我们需要减掉重复计算的对偶的情况，即$31-(31-(2^3-1))/2=19$中情况，除开五维单形，还有18个五维阿基米德多胞体。
3. 最后是稍微复杂的5-半立方体家族。首先它的Coxeter图本来就有两个支链的地位是一样的，只激活某个端点的情况都要去重，这样所有不同的激活方式一共有$31-2^3=23$种；其次激活长链末端的端点会得到5-正轴形，包括关于它的截角等延伸图形在内只要没激活短支链的都是重复的，这样只剩下$23-(2^3-1)=16$种。另外如果同时激活了两条短链上的圈，这相当于抹平了交错的两个顶点的区别，沦为跟5-立方体/5-正轴形家族中某个图形重复，所以这里还要减掉8种，最后真正只剩下8种唯一的五维阿基米德多胞体。

加起来一共有$29+18+8=55$种。是否我们已经枚举完所有五维阿基米德多胞体了呢？目前数学界还没有严格确切证明。

### 五维超立方体家族

这些阿基米德多胞体是什么样的呢？我们来看一下五维超立方体截角系列操作找找感觉。首先截角会在顶点处形成正五胞体，原来的四维超立方体胞腔变成截角超立方体。等截角截到棱中点时，截角超立方体变成截半超立方体。在这个基础上再截角，截半超立方体会变成过截角超立方体，顶点处的正五胞体会开始截角，等正五胞体再次截到棱中点变成截半正五胞体后，原来的四维立方体胞腔已经从过截角超立方体变成了截半正16胞体(即正24胞体)了，此时我们得到了过截半五维超立方体，它跟过截半五维正轴形是同一个图形，再继续截角就会变成对偶的五维正轴形的截角的逆过程，最终变成五维正轴形结束。![](/img/notation11.svg)别小看这些树疙瘩般的Coxeter-Dykin图，它们在李群李代数分类中有重要作用，不过那又是另一个水非常深的大坑了……以后有机会再聊。

至此我们都是看着Coxeter图在讨论五维图形，怎么可视化它们呢？我[在Tesserxel中](https://wxyhly.github.io/tesserxel/examples/#5d::demicube)通过把五维多胞体膨胀到超球面$\mathbb{S}^4$上，再通过球极投影到四维空间$\mathbb{R}^4$中，再使用Tesserxel渲染四维图形，不过说实话我看了后完全没有一点对五维几何产生直觉。

## 直和(Sum)与锥积(Join)
Schläfli符号的维基百科页面上还提到了另外几种有趣的图形扩展运算，第一个是我们早就熟悉的直积运算，比如三棱柱写成{3}$\times${}，p,q-直积形写成{p}$\times${q}。如果说直积是柱的类比，那么其它两种运算则是锥化推广到在几种图形之间的运算。

传统的锥可定义为一个图形上所有点和图形所在空间外一点连线形成的图形。在三维空间我们有双锥的概念，它是两个相同的锥把底面扣在一起得到的，这个图形可以看做一个图形跟垂直于该图形的线段上的所有点连线（当图形是凸的时候等价于整个取凸包）得到，在四维空间中的双圆锥则是都位于原点的两个绝对垂直的圆周的凸包。这种双锥其实可抽象为任意n维和m维图形之间的一种运算：将它们的几何中心放一起，然后让它们绝对垂直，互相连接所有的顶点，得到新的n+m维图形。

双锥其实跟传统锥完全不一样，传统锥要求锥点必须跟底面有一定距离，双锥则要求把几何中心放一起。再看一个例子：两个线段能够成什么锥？按双锥的定义把中心重合能得到一个菱形，但如果我们把一条线段向垂直方向平移，让它们异面，再连接所有端点可得到四面体。为了区分，得到中心完全重合的双锥运算叫做**直和**，写成$A+B$，它某种程度上是直积运算的对偶。但这种直和后的东西不太好命名，再叫双锥到了高维会产生歧义，英语叫tegum，大概是取凸包的含义，我建议中文叫“**棰**”，因为双锥跟纺锤形状类似。<!--翻译成英语时只说叫tegum即可，from Latin term tegere ("to cover")-->按这种命名方式，之前我们说的四维双圆锥(duospindle)该叫**双圆棰**(circular duotegum)。![两个线段的“棰”与“锲”](/img/5dobj08.svg?size=350x)那种垂直线段再平移后的得到的，是一种叫Join的运算，写作$A∨B$，有时也叫**锥积**(pyramid product)，可以理解为一种两头形状不同的垂直的楔子形状的东西，我称它为“**锲**”(英语disphenoid意思也差不多)<!--翻译成英语是就不提中文名称，直接说叫disphenoid就是了-->。传统单点的锥并不是一种棰，它其实是最简单的锲。棱锥锥和圆锥锥可以看做是线段跟多边形的锲、线段跟圆的锲，而任意n维和m维图形生成的锲是个n+m+1维的图形。最简单的非平凡锲是叫双圆锲(Duocone)<!--翻译成英语要说一下它是两个圆的锲，因为英语单词看不出来，不像中文字面意思就看出来了-->的五维图形。从定义出发容易验证直积、直和、锥积这三种运算各自都满足结合律。（Hint：这些图形的球极投影都能在Tesserxel中找到）


higherspace网站中（好像最近该网站已关停无法访问，[webarchive上只找到部分存档](https://web.archive.org/web/20250525165605/http://hi.gher.space/wiki/Main_Page)）和Polytope Wiki上也提到了这些运算，此外higherspace网站上还有很多形形色色的高维物体系统记号，下面我挑一些有意思的记号来系统讲解一下。

## 环体
上面的图形不管再复杂、维度再高，其拓扑上都等价于超球。下面介绍的一类叫超环体(toratope)的高维几何体则可以描述很多带有孔洞的图形：超环体是从点开始由加厚和直积两个操作来递归构造定义的。加厚也叫球化(spheration)，它把低维的图形放在高维空间中，给予一个均匀的厚度。例如把零维点放在二维空间中加厚得到圆，放在三维空间中加厚得到球。我们可以从圆和球出发再取加厚。把圆放在三维空间中加厚得到什么呢？这需要明确是实心圆盘还是空心圆周。实心圆盘加厚得到一种圆柱跟圆环的并集，空心圆周加厚成圆环。前者不是基本图形，而空心圆加厚直接能得到单一的圆环图形，因此我们约定，**待加厚的图形一定是没有边缘的光滑“流形”**。在这个定义下圆环面继续在四维加厚就可以得到圆环环。下面引入环体记号：什么都不写表示点，用I表示增加的一个空间坐标，用括号表示加厚，有

| 环体记号 | 名称  |
|---|---|
| 空白 | 点 |
| (II) | 圆 |
| ((II)I) | 圆环 |
| (((II)I)I) | 圆环环 |
| (III) | 球 |

由于一个I就代表一个坐标，所以这个图形所在空间的维数一定等于I的数量。事实上括号记号很方便跟图形方程互相转换，[点击此处显示转换过程](javascript:$('#tora-eq').toggle())。

<div style="display:none;background-color:var(--color-EEF)" id="tora-eq">

把每个I都分配一个坐标字母，把两个东西放一起就是把两个表达式平方后相加再开方，遇到括号则把表达式变成它减去一个固定的半径值。如((II)I)首先写成((xy)z)，然后变成 $\sqrt{(\sqrt{x^2+y^2}-r_1)^2+z^2}-r_2$，令表达式等于0整理一下就得到三维空间中环面的标准方程：$(\sqrt{x^2+y^2}-r_1)^2+z^2=r_2^2$

</div>

下面来看球环和环球。<!--球环spheritorus/环球torisphere-->它们是圆周和球面分别在四维空间中的加厚，即((II)II)和((III)I)。双圆环则是平圆环（也叫Clifford圆环，即两个圆周的直积）的加厚，通过比较方程我们可以发现双圆环的环体记号为((II)(II))，可以看出直积就是简单把两个图形写在一起。注意(I)不会出现在列表中，因为点在一维空间加厚成了线段，继续取边界才能加厚，但线段的边界是两个分离的点，会加厚成两个N维空间中相离的球，不产生新的基本图形，因此至此我们已经列举完了所有的三维和四维的环体。

前往五维之前，我们来理一下这些环体的命名：四维球环中的“球”代表的是**加厚时产生的截面是球**，环球的“球”的意思是环本身**加厚前的骨架是个球**。（我自己取的中文名称球环和环球，但凑巧英语翻译过来也这样叫）这种命名到了高维会造成混乱，需要换成加厚的截面的形状来系统命名：三维空间中给球面一个厚度，只在一个法向上加厚（一个线段）得到球壳，同理我们有四维超球壳、五维超球壳等等。在两个方向上的加厚体截面是圆，称为环，如三维的圆环和四维的圆环环，**原来的环球现在反而叫球环**，而原来的球环是圆周在三个方向上加厚的图形，截面是个球，需要起个新名字，我叫它“玮”。值得注意的是双圆环还是环，不是玮，因为两个圆周是一维的，直积后是二维，在四维空间中还有两个方向可加厚，截面还是圆周。<!--英语翻译时，我的自己的命名都不提，直接用polytopewiki上公认的名称列表即可，删掉这大段名称的讨论，从“前往五维之前，”开始都不要-->下面用表格总结一下四维环体：

| 环体记号 | 系统命名 | 俗名 | 加厚前的骨架 |
|---|---|---|---|
| (IIII) | 珍 |四维超球|点 |
| ((III)I) | 球环 |环球| 球面  |
| ((II)II) | 圆玮 |球环| 圆周 |
| (((II)I)I) | 圆环环 |圆环环| 圆环面 |
| ((II)(II)) | 双圆环 |双圆环| 两圆周直积 |

五维的环体有多少种呢？读者可以先自行想一想，答案下期揭晓。

## 括号体
还有一种有意思的东西叫括号体(bracketope)。它把通常的距离分成1-范数距离、2-范数距离和无穷范数三种距离得到对应范数下的圆，即菱形、圆形和正方形（关于不同范数的圆，可以看看[这篇文章的介绍](/archives/p-norm/)）。这种记号通过圆括号、尖括号、方括号来标记不同坐标使用什么范数来组合，跟三种形状直观对应，因此得名“括号体”：
| 括号符号 | 操作名称 | 距离范数 | 低维形状 |
|---------|---------|--------------|---------|
| `[ ]` | 直积 | ∞-范数 | 正方形 |
| `( )` | 球化/牟合 | 2-范数 | 圆形 |
| `< >` | 凸包 | 1-范数 | 菱形 |

用`I` 表示一个线段（或理解为一个坐标）作为基本的构建单元，搭配括号可得到下面的2/3/4维括号体列表：
### 2D括号体
| 括号记号 | 图形名称 | 方程 |
|---------|---------|-----|
| `[II]` | 正方形 |$\max(\|x\|,\|y\|)=1$|
| `(II)` | 圆形 |$x^2+y^2=1$|
| `<II>` | 菱形 |$\|x\|+\|y\|=1$|

### 3D括号体 
| 括号记号 | 图形名称 | 方程 |
|---|---|----|
| `[III]` | 立方体  |$\max(\|x\|,\|y\|,\|z\|)=1$|
| `(III)` | 球体 | $x^2+y^2+z^2=1$|
| `<III>` | 正八面体 |$\|x\|+\|y\|+\|z\|=1$|
| `[(II)I]` | 圆柱 | $\max(\sqrt{x^2+y^2},\|z\|)=1$|
| `<(II)I>` | 圆锥双锥 | $\sqrt{x^2+y^2}+\|z\|=1$|
| `(<II>I)` | 牟合方盖 | $(\|x\|+\|y\|)^2+z^2=1$|

列表没有罗列所有的可能组合，因为菱形(`<II>`)跟正方形(`[II]`)只是朝向不同，其实是一样的，且由于运算都有结合律，嵌套同种括号也是没必要的。我们希望能从括号记号直接能想象处物体的形状，而不是分析方程变成纯代数的游戏，因此下面四维的括号体列表我们不再写出方程，请读者自行寻找图形名称跟括号记号之间的规律。
### 4D括号体
| 括号记号 | 图形名称 |备注|
|---|---|---|
| `[IIII]` | 超立方体 | |
| `<IIII>` | 正十六胞体 |也是正八面体双锥 |
| `(IIII)` | 超球 | |
| `[(II)II]` | 圆柱柱 |也是正方形,圆-直积形 |
| `[(III)I]` | 球柱 | |
| `[<III>I]` | 正八面体柱 | |
| `[<(II)I>I]` | 圆双锥柱 |把两个倒扣的圆锥一起柱化升维，等价于两个倒扣的圆锥柱 |
| `[([II]I)I]` | 牟合方盖柱 | |
| `<[III]I>` | 立方体双锥 |两个倒扣的立方体锥 |
| `<[(II)I]I>` | 圆柱双锥 |两个倒扣的圆柱锥 |
| `<(III)I>` | 球双锥 | 两个倒扣的球锥|
| `<([II]I)I>` | 牟合方盖双锥 |两个倒扣的牟合方盖锥 |
| `[(II)(II)]` | 双圆柱 | 两圆的直积，也是两个绝对垂直的圆柱柱交集 |
| `<(II)(II)>` | 双圆锥 | 绝对垂直的圆,圆-凸包|
| `<(II)II>` | 绝对垂直的圆,菱形-凸包 |也是正方形,圆-凸包 |
| `([III]I)` | 牟合立方盖 | 三个垂直的圆柱柱交集 |
| `(<III>I)` | 牟合正八面盖 | 四个垂直于立方体体对角线的圆柱柱交集 |
| `([(II)I]I)` | 牟合圆柱盖 | 球柱与垂直的圆柱柱的交集 |
| `(<(II)I>I)` | 牟合圆双锥盖 | 也是圆和球的凸包、牟合方盖绕一个圆周的旋转体 |
| `([II]II)` | 二重牟合方盖|两个垂直的球柱交集，一种双球凸包（xyz、yzw朝向），也是牟合方盖绕中间方形的旋转体 |
| `([II][II])` | 牟合双方盖 | xz、yz、xw、yw四个方向的圆柱柱(或双圆柱)的交集|
<!--牟合xx盖的翻译：二重牟合方盖	Dicrind
牟合正八面盖	Octahedral Crind
牟合立方盖	Cubic Crind
牟合圆柱盖	Cylindrical Crind
双牟合方盖	Duocrind-->
最后一个图形**牟合双方盖**就是[上篇文章](/archives/crind/#牟合双方盖)留下的那个有着奇怪滚动压痕的图形。用传统的一维时间截面动画方式理解它会有些困难，但用2+2维分解的“二维时间截面动画”来理解要简单一些：选择了xy平面中的某个点后，zw平面内的图形就会随之变化。牟合双方盖的变化规律是：想象xy平面内有个固定大小的正方形，只要选的点在正方形内部，zw平面上就也对应正方形，但正方形的大小是正方形上的牟合方盖的厚度规律变化的，即让牟合方盖在xy平面上的投影是个正方形，它投影方向的厚度就作为zw平面上的正方形的缩放因子。

下篇文章我们会继续介绍五维的括号体，它们有更多的组合方式，想象它们的滚动也是不小的挑战。下面来看砖积。

## 砖积
对于图形 $A$，牟合 $A$ 盖最直接的定义是让 $A$ 按照“截圆周”的那种变化速率放大再缩小，一层一层堆叠上去，也就是前面说的用截面动画构造高维物体的方式。将牟合盖推广的自然思路就是把圆周换成其它某个图形 $B$，并且不仅限于在一个方向上堆叠，堆叠方向可以拓展。由于缩放比例必须是正数（负数取绝对值），所以图形 $B$ 至少要关于某个坐标轴对称。但砖积不仅仅是截面动画堆叠的推广，它的对称性更强，要求图形 $B$ 具有**砖对称性（brick symmetry）**：改变任意一个坐标的符号后得到的点仍在 $B$ 中，也就是说$B$ 关于每一个坐标平面都反射对称。

在这个条件下，给定一个具有砖对称性的 $n$ 维图形 $P$，以及 $n$ 个任意的图形 $A_1,\dots,A_n$，砖积 $P(A_1,A_2,\dots,A_n)$ 由所有“按 $P$ 中所有点各坐标方向的半宽分别缩放各 $A_i$”后得到的直积图形取并集构成，所以砖积后的图形的维数等于所有 $A_i$ 的维数之和。写成表达式则是$$P(A_1,A_2,\dots,A_n)=\bigcup_{k\in P}\left(k_1A_1\times k_2A_2\times \cdots \times k_nA_n\right)$$其中 $k_iA_i$ 表示把 $A_i$ 按点$k$的第 $i$ 个坐标分量 $|k_i|$ 缩放。由于 $P$ 具有砖对称性，这些缩放因子在整个指数图形上都能一致地取正数。

下面是一些具体的例子：
- 若$P$是单位正方形，则$P(A_1,A_2)$就是普通的直积$A_1\times A_2$，若$P$是单位n维超立方体，则$P(A_1,A_2,\cdots,A_n)$就是直积的连乘$A_1\times A_2\times \dots\times A_n$；
- 若$P$是单位菱形，则$P(A_1,A_2)$就是两绝对垂直图形的凸包，也记作$A_1 + A_2$，把$P$扩展为$n$维正轴形，则$P(A_1,A_2,\cdots,A_n)$就是$n$个绝对垂直图形的凸包$A_1+ A_2+ \dots + A_n$；
- 若$P$是单位圆，且$I$是一条线段，则$P(A,I)$就是牟合$A$盖；P(正方形，正方形)又是什么呢？答案就是之前我们提到的**牟合双方盖**。

从上面可以看到砖积确实是括号体的一般化推广，我们来总结一下：
| 括号符号 | 操作名称 | 砖积 |
|---------|---------|--------------|
| `[ ]` | 直积 | $正方形(A_1,A_2)$ |
| `( )` | 球化/牟合 | $圆(A_1,A_2)$ | 
| `< >` | 凸包 | $菱形(A_1,A_2)$ |

<!--球化/牟合英语就叫球化即可-->
注意这里的正方形和菱形不再等同，因为砖积运算依赖于选取的坐标系。

### 幂形

幂形(powertope)是砖积的特殊情形：当所有的$A_i$都相同，即 $A_1=A_2=\cdots=A_n=A$ 时，就把 $P(A,A,\dots,A)$记作$A^P$，读作“$A$ 的 $P$ 次幂形”。也就是说，幂形是**用一个具有砖对称性的指数图形 $P$ 去控制底图形 $A$ 在各方向上缩放**的结果。虽然我总觉得它在把数的幂运算推广到图形过程中不太自然，但这是我目前知道的唯一的幂在图形上的推广方式。

最简单的非平凡例子是**正三角形的正八边形次幂形（triangular octagoltriate）**这个四维图形，即砖积：正八边形(正三角形，正三角形)，它可以看作是两个不同大小三角形的直积的凸包：![三角形的八边形次幂形的构造示意图，黑色棱为凸包多产生的](/img/crind18.svg)第一个直积形是xy平面的三角形小、zw平面的大，第二个直积形是xy平面的三角形大、zw平面的小。两个不同大小三角形的直积本来由细长的3个三棱柱胞和扁大的3个三棱柱胞围成，但由于取了凸包，扁大的3个三棱柱胞变成了凸包内部的中空结构，取而代之的是凸包产生的一些别的胞。我最先以为是6个三棱台，但它们只是一些在凸包内部的中空结构，实际产生的是9个反棱台。要理解这个结构其实不难，直接看它的球极投影即可，[点击这里的链接](/three/octagotriate.html)打开球极投影交互页面。建议把边数参数$n$调大一些，反而比$n=3$时更容易看出连接规律。值得一提的是**正10边形的正八边形次幂形**的顶点有200个（每个10,10-直积形贡献100个顶点），把它们交错删去一半的顶点就可以得到有100个顶点的大反棱柱。![正12边形的正8边形次幂形的球极投影](/img/notation01.png)

三角形的八边形次方之所以能这样分接为凸包，是因为正八边形就是两个不同朝向的长方形的凸包，根据砖积的定义和正八边形的几何尺寸我们可知两种三角形的比例为$1+\sqrt{2}$。![正八边形可以看作两个矩形的凸包](/img/crind17.svg)

其它更复杂的情况如何呢？比如正十二面体的正十二面体次方是个什么图形？首先幂图形正十二面体是个三维图形，它需要三个正十二面体作为操作图形$A_1=A_2=A_3$，这样整个图形就是一个9维的高维图形了，我无法直观想象，也没有可视化它的手段。

## 其它记号

高维图形的几何非常多，远不止我们提到的这些。对点进行锥化、加厚、柱化操作则得到包含图形最多的Rotopes，然而这里面会产生圆环锥之类的带孔锥等奇怪的图形，Rotopes定义的图形太杂了，连环体都是它的子集。它还有个子集叫Tapertopes，是各个维度中的球和直积、锥化运算生成的所有图形。如果再把锥化剔除，只允许球和直积运算，则得到Rotatopes……然后甚至还有把括号体和环体组合在一起的符号体系，记号上约定在加厚成环的括号后打个星号，（[这里有帖子的备份](https://web.archive.org/web/20250708211355/http://hi.gher.space/forum/viewtopic.php?f=24&t=2612)），允许用不同的范数来加厚图形，得到一些方方的环，比如[这个Youtube视频展示了各种像正轴形、双圆柱枳、牟合方盖等等的双圆环](https://www.youtube.com/watch?v=0tnyZoEYyK4)、[这个Youtube视频还展示了三角形的双圆环](https://www.youtube.com/watch?v=sOYwtzwol94)……可惜的是很多higherspace网站的页面并没有备份，我再写这篇文章的时候已经找不到它们了……