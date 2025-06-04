## 讨论Optimization失败的时候如何把Gradient descent做好
（LF、L()=Loss Function）  
（Θ=未知数集合）  

当我们发现model训练不起来，一开始loss就很高→猜测gradient卡在0  
什么情況下gradient是0？  
	1. local minima，局部最小值  
	2. saddle point，鞍点  
使gradient为0的情況统计为critical point，临界点  
知道在临界点的情況是哪中，便可以决定接下来要做的处理  
![屏幕截图 2025-06-04 195016](https://github.com/user-attachments/assets/3222b91b-296a-4648-9727-d1d509e48970)

*WARNING OF MATH*  
要先知道LF的形状 
L(Θ)很复杂无法完整知道，但给定一组参数Θ'，Θ'的LF有办法被写出来，可用一串式子表示  
用无限项连加式（级数）来表示一个函数，这些相加的项由函数在某一点的倒数求得。
共有三项
	第一项：L(Θ')，当Θ跟Θ'相近时，L(Θ)与L(Θ')也相近
	第二项：(Θ-Θ')的转置矩阵乘上gradient的向量g，此g用來弥补Θ与Θ'的差距
		g=▽L(Θ')	gi=Θi对L的微分
	第三项：(Θ-Θ')的转置矩阵乘上H，再乘以(Θ-Θ')，用以填补足第二项未足够的Θ与Θ'的差距
		H，Hessian是一个矩阵，为L的二次微分
大重点：L(Θ)在Θ'附近可写成一个，跟gradient、Hessian有关的一个式子，而gradient与一次微分有关，Hessian与二次微分有关
![屏幕截图 2025-06-04 195453](https://github.com/user-attachments/assets/50bdbfe2-55b9-4d2b-8d30-a16d6eff9604)
 
Hessian今天走到一个critical point，意味着gradient为0→第二项(绿色)为0，因此用第三项(红色)来判断error surface，才能知道critical point是哪种情況
![屏幕截图 2025-06-04 200236](https://github.com/user-attachments/assets/3951bdee-9d23-4030-a6f7-07bfcd0b5631)

怎么根据Hessian来判断?
代号v表示Θ-Θ'
设v为任何值
	1.v的转置矩阵*H*v > 0 
		→ L(Θ)>L(Θ') ，因v必>0所以(Θ-Θ')>0
		→代表L(Θ') 是最低点
		→Local minima
	2.v的转置矩阵*H*v < 0 
		→ L(Θ)<L(Θ') ，因v必<0所以(Θ-Θ')<0
		→代表L(Θ') 是最高点
		→Local mixima
	3.有时>0有时<0
		→ L(Θ)有时>有时<L(Θ') 
		→代表L(Θ') 附近有些地方高有些地方低
		→saddle point
不太可能真的尝试所有的v，所以更简单的方法：线性代数理论
1. 对所有的v而言，v的转置矩阵*H*v > 0 
		→H为positive definite（正定矩阵）矩阵，其特性为eigen value（特征值）都是正数
		→只要观察H的eigen value（特征值）是不是全都正数，便可知道v的转置矩阵*H*v是否>0
		→Local minima
2. 对所有的v而言，v的转置矩阵*H*v < 0 
		→H为negative definite（负定）矩阵，其特性为eigenvalue都是负数
		→只要观察H的eigen value是不是全都负数，便可知道v的转置矩阵*H*v是否<0
		→Local maxima
3. 对所有的v而言，v的转置矩阵*H*v有时>0有时<0
		→只要观察H的eigenvalue是不是有正有负
		→Saddle point
结论
只要算出Hessian这个矩阵，并且观察其eigenvalue，便可知道现在的Critical point是什么情況
![image](https://github.com/user-attachments/assets/b07a8143-fcda-4891-9410-298fe06cb72f)

例子
史上最废的Network，只有两个参数w1、w2，并y=w1w2x
史上最废的Training data set，只有1个data：输入跟输出都是1
穷举w1和w2来画出Error Surface，图像化来看哪边有Critical Point，并观察哪些是saddle point哪些是Local minima
如果不穷举呢？如何知道哪个点是什么情況？
	把LF写出來，L=(y_hat-w1w2x)^2=(1-w1w2)^2
	現在來求，若w1w2都是0，此点是什么情況？
	求Gradient
	Gradient有兩個式子，分別是
		1.w1对L的偏微分
		2.w2对L的偏微分
	然后求Hessian，为一个2维矩阵，有四個式子，分別是
		1.w1对L微两次
		2.w2微w1微
		3.w1微w2微
		4.w2微两次
	把(0,0)帶入Hessian，可得4個式子答案分別是0，-2，-2，0
	再求eigenvalue，可發現其為2與-2
	因此此点为saddle point
![屏幕截图 2025-06-04 201244](https://github.com/user-attachments/assets/8f8269f2-91c7-4eca-9a00-2110fffc62fe)


[19:33](https://www.youtube.com/watch?v=QW6uINn7uGk&t=1173s) Don't afraid of saddle point
	如果是卡在鞍點，有機會可以放心！
	因為H會告訴我們參數可以update的方向
	(聽不懂)
[22:59](https://www.youtube.com/watch?v=QW6uINn7uGk&t=1379s&pp=0gcJCTAAlc8ueATH) 具體例子
	運算量其實非常大，實作上不實用，通常視為最終手段

	*End of WARNING*

[25:34](https://www.youtube.com/watch?v=QW6uINn7uGk&t=1534s) Saddle Point v.s. Local Minima
	誰比較常見？請聽一個故事：能進入四維空間的狄奧倫娜
[28:58](https://www.youtube.com/watch?v=QW6uINn7uGk&t=1738s&pp=0gcJCTAAlc8ueATH) 會不會我們發現的Critical Point，在其他維度空間，是有其他路可以走的呢？
[30:40](https://www.youtube.com/watch?v=QW6uINn7uGk&t=1840s) 實際例子，可以發現
	點：network
	縱軸：訓練時的Loss
	橫軸：Minimun ration，Eigenvalue分之正的Eigenvalue
	實作時，通常Eigenvalue都是有正有負，代表很少有Network真的走到Local minima

[33:20](https://www.youtube.com/watch?v=QW6uINn7uGk&t=2000s) Small Gradient