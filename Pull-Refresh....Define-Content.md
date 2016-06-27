##下拉刷新、上拉加载
PullRefreshListener<T, R>（所有需要的场景，View去集成PullRefreshListener<T, R>）
		
	//<T>pull up To Refresh Data
	//<R>pull down To Load More Data

	public interface PullRefreshListener<T, R> 
		extends OnRefreshListener, OnLoadMoreListener {
	
    	void onRefreshData(T data);

    	void onLoadMoreData(R data);

    	void onCompleteRefresh(String action);

    	void onReload();
	}


##**Override：**
	@Override
    public void onLoadMore() {
        presenter.onLoadMore();//上拉加载更多的逻辑
    }

    @Override
    public void onRefresh() {
        presenter.onRefresh();//下拉刷新的逻辑
    }

    @Override
    public void onCompleteRefresh(final String action) {
        mPvlLayout.onCompleteRefresh(action);//请求完成后的动作
    }

    @Override
    public void onLoadMoreData(List<String> data) {
        mAdapter.addAll(data);//上拉加载返回的数据
    }

    @Override
    public void onRefreshData(List<String> data) {
        mAdapter.swapData(data);//下拉刷新返回的数据
    }

    @Override
    public void onReload() {
        presenter.onRefresh();//请求失败点击重新请求的动作
    }
    
##**java文件**
	RecyclerView替换为ClassicRecyclerViewLayout即可获得上拉刷新，下拉加载~
	
	使用方式：
	
		定义:
		ClassicRecyclerViewLayout mLayout;
		
		RecyclerView mRecyclerView;

	
##初始化
	mLayout.setPullListener(this);
	mLayout.setRefreshFailed(this);
	mRecyclerView = mPvlLayout.initRecyclerView();//其他使用方式和RecyclerView一样
	
	
##**xml**
		将:
		<android.support.v7.widget.RecyclerView
        	android:id="@+id/rv_layout"
        	android:layout_width="match_parent"
        	android:layout_height="match_parent"/>
        替换为-->
		<view.library.refresh.ClassicAllRecyclerView
        	android:id="@+id/pvl_layout"
        	android:layout_width="match_parent"
        	android:layout_height="match_parent" />
 
 
##xml属性
	app:autoRefresh="true" 进入是否自动刷新
	
	app:loadAnimation="true" 进入是否有加载动画
	
	默认都为true！
	
##状态常量
	public class ClassicConstant {
		//刷新完成
    	public static final String refreshComplete = "REFRESH_COMPLETE";
    	//加载完成
    	public static final String loadMoreComplete = "LOAD_MORE_COMPLETE";
    	//Load Data 失败（首次进入动画）
    	public static final String onFailedComplete = "ON_FAILED_COMPLETE";
	}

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
	
