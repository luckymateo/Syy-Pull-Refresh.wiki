##自定义Content

	<com.aspsine.swipetoloadlayout.SwipeToLoadLayout
        android:id="@+id/swipeToLoadLayout"
        android:layout_width="match_parent"
        android:layout_height="match_parent"            **下面三个View顺序可随意**
        android:visibility="gone"
        app:swipe_style="classic">

        <include
            android:id="@id/swipe_refresh_header"    ....此处名字不要修改
            layout="@layout/layout_classic_header" />

        <~AnyView~
            android:id="@id/swipe_target"            ....此处名字不要修改
            android:layout_width="match_parent"
            android:layout_height="match_parent" />

        <include
            android:id="@id/swipe_load_more_footer"  ....此处名字不要修改
            layout="@layout/layout_classic_footer" />

    </com.aspsine.swipetoloadlayout.SwipeToLoadLayout>
    
    
##原理
SwipeToLoadLayout 中分别会去加载 **headerView footerView  SwipeView**

	headerView --> swipe_refresh_header
	footerView --> swipe_load_more_footer
	SwipeView --> swipe_target
	
所以

	<com.aspsine.swipetoloadlayout.SwipeToLoadLayout
		~
		~
	</com.aspsine.swipetoloadlayout.SwipeToLoadLayout>
	
	中包裹的被刷新内容，如果布局比较复杂，将其放进一个父布局
	
	例如：
	<FramLayout android:id="@id/swipe_target">
		~
		~
	</FramLayout>

##附录

   **自定义实现得自己去写加载动画等相关代码，目前项目中用到的不是太多，所以不在此详解，有需要的地方可参考本文Demo。。（ClassicAllRecyclerView 中已经将加载动画封装，可供参考）**

