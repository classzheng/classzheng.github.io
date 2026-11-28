# 手动推导Gödel第一不完备定理  
> 能在学校里手推Gödel第一不完备定理的我真是闲的9 

手动推导Gödel第一不完备定理并不十分困难，毕竟我已经做到了啊 (bushi)  
这里很大一部分是 [第15章：一致性与完备性——形式系统的两堵墙 | 推理王国](https://datawhalechina.github.io/reasoning-kingdom/volume2/chapter15/) 的延续。毕竟原文要考虑的对象是初学者，依然还是 ~~豆包笔法~~ 。这里我试着自己从头到尾推了一遍。

## 1. Gödel编号  
Gödel编号存在的意义之一是将逻辑命题直接转化为代数命题，此时对于任意命题均可对应到唯一的一个Gödel编号。首先我们对逻辑命题的各个组成部分编码，举个例子，考虑符号集
$$
\{P,\to,\neg\},\\
P\mapsto 0;\quad\to\mapsto1;\quad\neg\mapsto2;\quad\text{etc.}
$$
也就是说，各个子公式都可以编码成一个自然数。然后，对于任意命题S，我们通过素数幂来编码：
$$
\text{For } S:=P\to\neg\neg P,\\
\text{denote the Gödel number of }(S)=\\2^0\times3^1\times5^2\times7^2\times11^0
$$
因为我们可以进行质因数分解，所以S的Gödel编号对应唯一一个命题S，同时S也对应唯一一个Gödel编号。此时记函数\[Gödel:\mathcal U\to N;\ Gödel^{-1}:N\to\mathcal U\]表示Gödel编号及其反函数。  
同理对于公式列表L，也可以用素数幂的方法给定编码，此处略去。

## 2. 应用函数\[appl\]和不动点的构造

考虑构造应用函数\[appl:=\lambda ymn.Gödel^{-1}(y)[m:=n]\]，也就是对Gödel编号为y的公式中一切m替换为n。这本质上是对一个Gödel编号为y且形参为m的函数应用实参n的函数。这样的好处是我们把不动点构造出来了，也就是
$$
\text{For }D(t):=appl(t,\Phi_1,\Phi_2)\text{, denote }d(x):=Gödel(D(x)).
$$
此时的\[\Phi_1,\ \Phi_2\]是自由变量，视作与函数D无关。注意到对任意谓词\[P:\mathcal U\to\mathcal U\]，记其形参为x，则有
$$
\text{Let }\Phi_1=\Phi_2=\Phi_0, \text{then }D(p)=appl(p,x,d(p))=P(D(p)).
$$
此时记\[G:=D(p)\]，且取谓词\[P:=\neg Provable\]表示不可证，便构造出Gödel句。
$$
G=\neg Provable(G)
$$
此时考虑

- G可证，即可证\[\neg Provable(G)\]，自相矛盾；
- G不可证，则不可证\[\neg Provable(G)\].

综上，\[\exist G:\mathcal U, \text{ such that } \neg Provable(G):\mathcal U\]，证毕。\[\Box\]
