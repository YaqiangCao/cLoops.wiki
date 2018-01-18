<img src="https://github.com/YaqiangCao/cLoops/blob/master/pngs/cLoops.png" width="100%" alt="Overview">

------
## cLoops简介 
cLoops (see loops) 是一个快速寻找3D染色体高通量数据(例如ChIA-PET,Hi-ChIP,Hi-C)中高精度相互作用区域（loops）的软件，相比类似的软件，我们的速度快，精确度高，不需要GPU。可以从[YaqiangCao cLoops](https://github.com/YaqiangCao/cLoops)得到开发者版本或者[Hanlab cLoops](https://github.com/han-lab/cLoops)得到稳定发布版本。     

如果您觉得cLoops有用，请引用我们的文章：
### cLoops: a clustering based loops calling method for ChIA-PET, HiChIP and Hi-C ###   

如果需要帮忙调试参数或者提供相关意见，请在[cLoops issue](https://github.com/YaqiangCao/cLoops/issues)中提出；如果需要合作分析，请先联系caoyaqiang@picb.ac.cn。    

------
## cLoops算法流程图 
<img src="https://github.com/YaqiangCao/cLoops/blob/master/pngs/workflow.png" width="100%" alt="Overview">

------
## 1.安装
在安装cLoops前， 请分别安装好依赖包：[scipy](https://www.scipy.org/),[numpy](http://www.numpy.org/), [seaborn](https://seaborn.pydata.org/), [pandas](http://pandas.pydata.org/) and [joblib](https://pythonhosted.org/joblib/)。 如果安装scipy遇到困难，请参考[Anaconda](https://docs.continuum.io/anaconda/) 或者 [SAGE](http://www.sagemath.org/)。
目前cLoops仅支持linux以及支持bash的macOS。
```
wget https://github.com/YaqiangCao/cLoops/archive/0.5.tar.gz -O cLoops.tar.gz
tar xvzf cLoops.tar.gz
cd cLoops-0.5
python setup.py install
```
如果要安装cLoops到特定目录，请参考[这里](https://docs.python.org/2/install/index.html)。

------
## 2.测试安装
```
cd examples
run run.sh
```  
如果测试数据处理没有报错，即可正常使用。

------
## 3.参数及数据测试

### 使用cLoops 
可以通过cLoops -h查看所有选项设置，下面我们讲解一下一些关键参数。    

例如:
```     
cLoops -f my_data.bedpe.gz -o my_data_prefix -eps 2000 -minPts 25
```     

### 必要参数
a. -f/FNIN   
输入需要处理的[bedpe格式](http://bedtools.readthedocs.io/en/latest/content/general-usage.html)的PETs文件（gzip压缩的也可以）-f A.bedpe.gz ; 或者是技术重复或生物重复的数据 -f A.bedpe.gz,B.bedpe.gz,C.bedpe.gz

b. -o/FNOUT    
输出文件的前缀名 -o my_data_prefix

c. -eps/EPS   
cDBSCAN中关键的参数，判定相邻点之间的距离参数，可以是单个值也可以是以英文逗号为分隔符的几个值; 对于具有sharp峰型的ChIA-PET数据，例如CTCF, 通常使用模型自动估计 -eps 0; 但是对于富集区域宽的ChIA-PET数据，例如H3K27ac/H3K4me1 经验参数设置-eps 2000,5000；对于HiChIP或者HiC等较为稀疏的数据，通常我们设置的eps更多一点 -eps 2000,4000,6000,8000,10000;请注意，eps值越多算法需要的时间越长，原理上相当于对每个eps跑一下得到结果最后合并所有的结果。当然也可以选择比较小的染色体，跑一系列的eps，然后可视化看一下结果选择合适的那个。

d. -minPts/MINPTS         
cDBSCAN中重要参数，聚类中类的最小数量，通俗解释即要求一个loop中至少有几个PETs，一般情况是测序深度深的就设大一点，浅的就设小一点；对于ChIA-PET数据，通常我们设置 -minPts 5; 对于HiChIP或Hi-C数据，请设大一点，例如10开始然后倍增。

e. -hic/HIC   
处理HiChIP或者高精度的HiC数据时，选择使用。因为在处理ChIA-PET数据和HiChIP数据的统计严格度是不一样的，默认值是No；-hic 1开启。对于ChIA-PET数据，cLoops给出的各种p-values和距离相关性很弱，而在HiChIP和HiC数据里面，超几何检验的p-value会和距离相关性较强，因此在-hic 1选项中，我们依靠poisson & binomal的p-values来筛选结果。 

### 可选参数   
f. -p/CPU   
进行数据处理的CPU数量，默认是1，表示只用一个CPU处理，-p 1; 也可以设置成-1，启动所用CPU进行数据处理。由于每个CPU处理一条染色体上的数据，所以并行情况下有可能导致爆内存，尤其是Hi-C或者HiChIP数据。>200M PETs的最大一条染色体占用内存大概30G左右。接下来的版本中我们会优化内存使用。

g. -c/CHROMS    
数据处理中选定的染色体，默认是所有染色体上的数据。通常我们可以去除一些非常规的染色体数据，例如chr22_KI270876v1_alt。例如设置成-c chr21, chrX, chrY 即只对这三条染色体的数据call loops。

h. -w/WASHU   
将得到的loops转化成WashU epigenome browser可视化的文件，默认值是No； -w 1 开启转换。

i. -j/JUICE    
将得到的loops转化成JuiceBox可视化的文件，默认值是No; -j 1 开启转换。

j. -s/TMP   
保留数据处理中产生的中间文件，这些文件可用于一些我们的小scripts:jd2washU,jd2juice,jd2fingerprint,jd2saturation和deloops，默认值No; -s 1 开启存储。

k. -cut/CUT     
首先去除数据中中噪音数据点的距离，默认值是0，通过数据估计得到相应cutoff值。

### 测试及调参   
通常我们选择[人类chr21上的数据](https://github.com/YaqiangCao/cLoops_supplementaryData/blob/master/examples/GSM1872886_GM12878_CTCF_ChIA-PET_chr21_hg38.bedpe.gz)，或者小鼠chr19上的数据测试一下数据的质量或者根据测序深度调整一下**minPts**的设置，由于测试数据是ChIA—PET数据，cLoops可以直接估计eps:
```
cLoops -f human_chr21.bedpe.gz -o human_chr21 -minPts 5 -w 1 -j 1 -s 1
```

------
## 4.输出格式及格式转换     

输出文件中有.loop文件，格式如下：

参数名|意义
------|---
loopId|loop的ID，例如chr1-chr1-1
ES|loop的富集值，是loop中观测的PETs与周边相同大小区域的平均PETs的比值
FDR|loop的FDR值
binomal_p-value|binomal test的p值
distance|loop的anchors中心点距离
hypergeometric_local_FDR|hypergemetric test中的FDR值
hypergeometric_p-value|hypergemetric test中的p值
iva|anchor A的基因组区域，例如chr1:5000-10000
ivb|anchor B的基因组区域
poisson_p-value|poisson test中的p值
ra|在anchor A区域中的单端reads数量
rab|loop中的PET数量
rb|在anchor B区域中的单端reads数量
poisson_p-value_corrected|poisson test中修正的p值
binomal_p-value_corrected|binomal test中修正的p值
hypergeometric_p-value_corrected|hypergemetric test中修正的p值
significant|loop显著值，1.0是显著的，0.0是不显著的

### 文件转化     

我们可能需要将.loop文件转化成BED，BEDPE格式，我们可以选择其中的**iva**,**ivb**直接分解转化相应的BED，BEDPE格式。或是选项中-j 1的时候，带有juicebox.txt后缀名文件的前六列即可当做一个bedpe文件，然后使用bedtools等进行和其他数据得比较。

### 其他输出文件     

文件类型|意义
--------|---
.jd|PETs二维坐标的二进制储存文件，可用于jd2washU或者jd2juicer，可以使用joblib.load直接读取
disCutoff.pdf|相应eps下，self-ligation和inter-ligation的PETs距离分布示意图，可以根据此图判断设定的eps是否合适
juicebox.txt|可用juiceBox中显示loops
washU.txt|可用于washU epigenome browser中显示loops

------
## 5.示例
下面所有BEDPE文件，处理的结果，以及log文件都可以在[样例](https://github.com/YaqiangCao/cLoops_supplementaryData/tree/master/examples)中找到。

### a. ChIA-PET数据    
我们提供了一个来自GM12878 CTCF ChIA-PET ([GSM1872886](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM1872886))的测试数据，只取了hg38上chr21的数据。**eps**可以自动估计，**minPts**默认是5，**-w 1**选项能够产生用于[washU epigenome browser](http://epigenomegateway.wustl.edu/browser/)可视化文件，**-j 1**选项将产生在[Juicebox](https://github.com/theaidenlab/juicebox)可视化文件，**-s 1**可以保留中间文件，用于转换成Juicebox的.hic文件或者washU的long-range interaction track文件。
```   
wget https://github.com/YaqiangCao/cLoops/blob/master/examples/GSM1872886_GM12878_CTCF_ChIA-PET_chr21_hg38.bedpe.gz
cLoops -f GSM1872886_GM12878_CTCF_ChIA-PET_chr21_hg38.bedpe.gz -o chiapet -w 1 -j 1 -s 1
```   
对于具有sharp峰型的ChIA-PET数据，像这里的CTCF，你可以得到inter-ligation和self-ligation PETs的距离分布示意图如下。非常理想的情况，即两个距离分布能很好的分开。   
<img src="https://github.com/YaqiangCao/cLoops/blob/master/pngs/chiapet_disCutoff.png" width="100%" alt="Overview">

如果您实验的结果不像这种通过自动估计的**eps**的结果，可能你的ChIA-PET数据是宽峰型的（像H3K27ac）或者精度不够，请使用一条染色体较小的数据（人类chr21或者小鼠chr19），设置一系列**eps**测试数据，然后选择能产生区分距离分布比较好的最小**eps**，或者直接设置成-esp 2000,5000。

对于ChIA-PET数据，我们推荐使用washU进行可视化，可以通过我们的jd2washU将中间坐标文件转换成其track, jd2washU需要环境中存在[bedtools](http://bedtools.readthedocs.io/en/latest/),[bgzip & tabix](http://www.htslib.org/doc/tabix.html)。
```
jd2washU -d chiapet -o chiapet       
```   
辅以相应的ChIP-seq等数据，可以得到例如下图的可视化结果：
<img src="https://github.com/YaqiangCao/cLoops/blob/master/pngs/chiapet_washU.png" width="100%" alt="Overview">


### b. HiChIP数据     
我们提供了两个生物重复的GM12878 cohesin HiChIP数据，只取了hg38上chr21数据，使用如下参数找loops。**-hic 1**选项用来设置类似Hi-C数据的cutoff，如上面提及。
```
 wget https://github.com/YaqiangCao/cLoops_supplementaryData/blob/master/examples/GSE80820_GM12878_cohesin_HiChIP_chr21_hg38_bio1.bedpe.gz
 wget https://github.com/YaqiangCao/cLoops_supplementaryData/blob/master/examples/GSE80820_GM12878_cohesin_HiChIP_chr21_hg38_bio2.bedpe.gz
 cLoops -f GSE80820_GM12878_cohesin_HiChIP_chr21_hg38_bio1.bedpe.gz,GSE80820_GM12878_cohesin_HiChIP_chr21_hg38_bio2.bedpe.gz -o hichip -eps 1000,2000,4000,6000,8000,10000 -minPts 50 -s 1 -hic 1 -w 1 -j 1
```
对于HiC和HiChIP数据，我们推荐使用Juicebox进行可视化，可以通过我们的jd2juice将中间文件转换成.hic文件：
```
jd2juice -d hichip -o hichip -org hg38 
``` 
调整一下Juicebox的Resolution，Color Range以及只在右上角显示loops即可得到如下结果, Hi-C的较为类似。需要注意的是，由于Juicebox的resolution的问题，例如最小5k的情况下，有些anchors比较小的loops会显示成一条线，因此我们不推荐用Juicebox显示ChIA-PET的结果。
![](https://github.com/YaqiangCao/cLoops/blob/master/pngs/hichip_juicebox_example.png) 

### c. Hi-C数据      
我们提供了GM12878 Hi-C，只取了mapping在hg38的chr21数据，使用下面代码来找loops，和HiChIP的差异不大。
```
 wget https://github.com/YaqiangCao/cLoops_supplementaryData/blob/master/examples/GSM1551552_GM12878_HiC_chr21_hg38.bedpe.gz
 cLoops -f GSM1551552_GM12878_HiC_chr21_hg38.bedpe.gz -o hic -w 1 -j 1 -s 1 -eps 2000,4000,6000,8000,10000 -minPts 30 -s 1 -hic 1
```   

------
## 其他数据
我们正在针对[GRID-seq](https://www.nature.com/articles/nbt.3968) 以及[Capture Hi-C](https://www.nature.com/articles/ng.3286)做一些算法适配以及调参，希望能很快推出可用版本。如果您开发的测序方法得到的heatmap类似于ChIA-PET, HiChIP和Hi-C，通过调整**minPts** 和**eps** 理论上也可以适用，如果需要合作调参或适配算法，请先联系caoyaqiang@picb.ac.cn。
