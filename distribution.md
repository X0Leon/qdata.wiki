## pip & wheel

python源码如何打包？如何发布成供大家使用的库？

### 包制作工具：setuptools

曾经Python还有其他类似功能的包管理工 具，如distribute、distutils等，不过目前绝大多数Python项目都开始统一使用更友好的setuptools。setuptools的常见使用方式是在Python项目中新建一个setup.py，里面提供的各种关键字描述项目的元信息，包括名字、版本、 文件等等。

写好后就可以通过python setup.py [command]执行setuptools提供的各种子 命令，比如编译、安装、测试、制作各种格式的软件安装包等等。

对于一份Python项目的源代码，如果它已经写好了setup.py，可以方便的通过setuptools将它安装到系统：

    $ python setup.py install

目前，使用setuptools制作的软件安装包常见格式有：source、binary: egg、binary: wheel

    $ python setup.py sdist
    $ python setup.py bdist_egg
    $ python setup.py bdist_wheel

分别生成.tar.gz/.egg/.whl三种格式的软件安装包，其中第一个和第三个常用，可以通过pip来安装管理，第二种已经过时。

### 分发工具：pip

setuptools解决了Python软件包的制作问题，那如何分发它们呢？

Python本身提供了PyPI 基础设施与相应的pip命令行工具来做这件事。你可以将生成好的软件包通过

    $ python setup.py upload

通过网络上传到PyPI，当然也可以直接通过[网页版](https://pypi.python.org/pypi)来注册完成。 上传成功后，其他人就可以直接通过pip命令安装你上传的软件包：

    $ pip install {package_name}

### 安装格式：wheel

wheel是Python官方推荐的新一代Python项目发布格式，新版本的pip可以直接从PyPI上下载安装wheel格式的安装包。

* 单安装文件，你是希望从源码文件夹下执行一系列命令编译安装一个Python项目，还是 直接通过一个文件安装呢？
* 依赖处理，安装程序会帮你自动安装相关依赖的Python库。
* 二进制发布格式，当项目包含需要编译生成的extension时，可以将编译好的.so/.dylib/.dll等动态链接库直接一并打包，实现“一次编译，到处运行”的效果，而不是每次都在终端重新编译生成。这点在大规模服务器上批量部署 Python程序项目非常重要。可惜的是，目前wheel仅在windows和mac os平台支持这个特性，Linux平台由于各种原因还不支持。

### 上传至pypi

上传至官方仓库，供别人下载使用：[上传至pypi的方法](https://packaging.python.org/distributing/#uploading-your-project-to-pypi)