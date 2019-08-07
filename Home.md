使用方式：
1、root build.gradle中添加仓库地址：

	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
2、app module build.gradle中添加依赖：

	dependencies {
	        implementation 'com.github.zhangjianliang110:color-shadow_drawable:v1.0'
	}

3、详细说明及效果图：
    https://blog.csdn.net/u010577768/article/details/85008025