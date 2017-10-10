> 注：引用的网址很随意不一定是原始论文，选的是我好找的，打开速度快的，内容还可以的。每个列表都不完整省去了最后一句话：待补充。

# Why（为什么研究，因为

几个计算复杂度大大优于目前经典算法的量子算法被发现。以Shor算法为例：

* [量子计算机与离子阱实验（刚讲完RSA与Shor算法）](http://www.iontrap.net/notes/2017/09/25/QCITE/)

可能解决指数复杂度的量子多体模拟问题。以Ising模型为例：

* [Ising模型（暂时只讲完经典部分）](http://www.iontrap.net/notes/2017/09/25/IsingModel/)
* [Ising模型量子模拟Nature文章](http://www.nature.com/nature/journal/v465/n7298/abs/nature09071.html)

可能解决发热与能耗问题的量子可逆计算。关键词：信息熵，热力学第二定律

* [可逆计算](https://en.wikipedia.org/wiki/Reversible_computing)

解线性方程组类：
* [加速Google的PageRank搜索排名算法](https://www.technologyreview.com/s/426348/quantum-pagerank-algorithm-outperforms-classical-version/)
* [目前炒的比较火的量子机器学习算法](https://en.wikipedia.org/wiki/Quantum_machine_learning)

理论计算机界研究得比较多的：
* [Grover算法](https://en.wikipedia.org/wiki/Grover%27s_algorithm)

参考：
* [Quantum Computation and Quantum Information-Nielsen](http://www-reynal.ensea.fr/docs/iq/QC10th.pdf)
* [量子计算机研究-李承祖](http://www.imqmd.com/income/Bei_hai_2011/%E6%9D%8E%E6%89%BF%E7%A5%96_%E5%9B%BD%E9%98%B2%E7%A7%91%E5%A4%A7.pdf)

# What（什么是

## 量子计算机

量子比特：
* 量子比特：维度为2的量子态/二能级系统
* 多量子比特：量子态直积
* 量子测量：密度矩阵求偏迹

量子门：
* [Bloch球上的旋转与Pauli矩阵](http://www.vcpc.univie.ac.at/~ian/hotlist/qc/talks/bloch-sphere-rotations.pdf)
* [通用量子门](https://en.wikipedia.org/wiki/Quantum_gate#Universal_quantum_gates)
* [通用可逆量子门（可用于证明量子计算机能完成所有经典计算）](https://en.wikipedia.org/wiki/Toffoli_gate)

量子电路：
* [量子电路描述语言QASM](https://www.media.mit.edu/quanta/qasm2circ/)

参考：
* [Lecture Notes for Physics Quantum Information and Computation-Preskill](https://www.lorentz.leidenuniv.nl/quantumcomputers/literature/preskill_1_to_6.pdf)
* [量子信息概论-郭光灿](http://wls.iphy.ac.cn/Chinese/1219/1/lzgx/0.pdf)

## 离子阱

参考：
* [Quadrupole ion trap](https://en.wikipedia.org/wiki/Quadrupole_ion_trap)
* [RMP综述](https://journals.aps.org/rmp/abstract/10.1103/RevModPhys.75.281)
* [离子阱量子计算/精密测量的祖师爷拿了2012年诺奖](http://www.wuli.ac.cn/CN/10.7693/wl20130401)

# Who（这些喵在玩

离子阱喵：
* [Monroe（Yb 171）](http://iontrap.umd.edu/)
* [Blatt（Ca 40）](http://quantumoptics.at/en/)
* [Oxford（Ca 43）](https://www2.physics.ox.ac.uk/research/ion-trap-quantum-computing-group)
* [NIST](https://www.nist.gov/pml/time-and-frequency-division/ion-storage)
* [Berkeley](http://physics.berkeley.edu/research/haeffner)

超导喵：
* [Martinis](http://web.physics.ucsb.edu/~martinisgroup/)
* [量子云计算IBM Q](https://www.research.ibm.com/ibm-q/)

# How（不知道

实验综述：
* [四杆阱/Yb离子-Olmschenk](http://iontrap.umd.edu/wp-content/uploads/2013/10/olmschenk_thesis_2009.pdf)
* [囚禁离子系统](https://www.szhang.net/notes/2015/10/05/trapped-ion/)
* [刀片阱/5比特量子计算机-Debnath](http://iontrap.umd.edu/wp-content/uploads/2013/10/Shantanu_Debnath_ThesisV1.pdf)

代码/设计：
* [JQIamo](https://github.com/JQIamo)
* [nist-ionstorage](https://github.com/nist-ionstorage)
* [HaeffnerLab](https://github.com/HaeffnerLab)
* [m-labs](https://github.com/m-labs)

真空系统：
* [很多人的本科毕业论文就是搭真空系统（顺带也做个螺旋谐振腔）](https://www.amherst.edu/system/files/Phyo%20Kyaw.pdf)
* [主要原料就是那几个大组的博士论文，还有Kurt J. Lesker的管道](http://www.lesker.com/)
* [Kimball Physics的腔](http://www.kimballphysics.com/)
* [SAES的泵](https://www.saesgetters.com/products/nextorr-pumps)
* [AccuGlass的线和连接件](https://accuglassproducts.com/home.php)
* [以及代理不靠谱准备弃的某公司](https://www.mdcvacuum.com/MDCMain.aspx)
* [螺旋谐振腔理论计算](https://link.springer.com/article/10.1007/s00340-011-4837-0)
* [基于MOSFET Inverter的RF产生放大“魔法”电路](http://aip.scitation.org/doi/10.1063/1.3558569)
* [好用的电路模拟网页](http://www.falstad.com/circuit/)

宏观阱设计：
* [RMP综述（文末代码网站已挂）](http://journals.aps.org/rmp/abstract/10.1103/RevModPhys.82.2609)
* [我们自己写了套势场模拟（边界元）和运动模拟（Euler法）](https://github.com/iontrapnet/BEM)
* [势场模拟有限元边界元都可以，有商业软件COMSOL](http://www.comsol.com/)
* [或者CPO](https://electronoptics.com/Products/CPO3D)
* 请@Ricardo-May补充

芯片阱设计：
* [芯片阱模拟工具](https://github.com/nist-ionstorage/electrode)
* [芯片阱设计指南](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4883307/)
* [高光学孔径芯片阱](http://prod.sandia.gov/techlib/access-control.cgi/2016/160796r.pdf)
* 请两位（不认得你们的GitHub账号）补充
