##下拉刷新、上拉加载
PullRefreshListener<T, R>（所有需要的场景，View去集成PullRefreshListener<T, R>）
		
	<T>pull up To Refresh Data , <R>pull down To Load More Data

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
        mLayout.onCompleteRefresh(action);//请求完成后的动作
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
	mRecyclerView = mLayout.initRecyclerView();//其他使用方式和RecyclerView一样
	
	
##**xml**
		将:
		<android.support.v7.widget.RecyclerView
        	android:id="@+id/rv_layout"
        	android:layout_width="match_parent"
        	android:layout_height="match_parent"/>
                (ClassicNoPullDownRecyclerView 无下拉刷新、ClassicNoPullUpRecyclerView 无上拉加载)
                根据需求选择......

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
	
