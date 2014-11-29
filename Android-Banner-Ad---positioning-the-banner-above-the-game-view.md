Currently, the only tutorials available on the cocos2d-x site describe displaying the banner so that the banner overlaps the game scene.  It is possible to separate the banner and the game into discrete views that work something like this:
```
<RelativeLayout>
  <LinearLayout>banner</LinearLayout>
  <LinearLayout>game</LinearLayout>
</RelativeLayout>
```
To achieve this, change Cocos2dxActivity to look something like this (changes are mostly in `init` and the `abstract getBannerView` method):
```
package org.cocos2dx.lib;
//imports here

public abstract class Cocos2dxActivity extends Activity implements Cocos2dxHelperListener {

	protected final static String TAG = Cocos2dxActivity.class.getSimpleName();
	
	protected Cocos2dxGLSurfaceView mGLSurfaceView;
	protected Cocos2dxHandler mHandler;	
	protected static Cocos2dxActivity sContext = null;
	protected Cocos2dxVideoHelper mVideoHelper = null;
	
	public static Context getContext() {
		return sContext;
	}
	
	protected void onLoadNativeLibraries() {
		try {
			ApplicationInfo ai = getPackageManager().getApplicationInfo(getPackageName(), PackageManager.GET_META_DATA);
			Bundle bundle = ai.metaData;
			String libName = bundle.getString("android.app.lib_name");
    		System.loadLibrary(libName);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	// ===========================================================
	// Constructors
	// ===========================================================
	
	@Override
	protected void onCreate(final Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);

		onLoadNativeLibraries();

		sContext = this;
    	this.mHandler = new Cocos2dxHandler(this);
    	
    	Cocos2dxHelper.init(this);
    	
    	this.init();
    	if (mVideoHelper == null) {
    		mVideoHelper = new Cocos2dxVideoHelper(this, mFrameLayout);
		}
	}
	
	// ===========================================================
	// Getter & Setter
	// ===========================================================

	// ===========================================================
	// Methods for/from SuperClass/Interfaces
	// ===========================================================

	@Override
	protected void onResume() {
		super.onResume();

		Cocos2dxHelper.onResume();
		this.mGLSurfaceView.onResume();
	}

	@Override
	protected void onPause() {
		super.onPause();
		
		Cocos2dxHelper.onPause();
		this.mGLSurfaceView.onPause();
	}
	
	@Override
	protected void onDestroy() {
		super.onDestroy();
	}

	@Override
	public void showDialog(final String pTitle, final String pMessage) {
		Message msg = new Message();
		msg.what = Cocos2dxHandler.HANDLER_SHOW_DIALOG;
		msg.obj = new Cocos2dxHandler.DialogMessage(pTitle, pMessage);
		this.mHandler.sendMessage(msg);
	}

	@Override
	public void showEditTextDialog(final String pTitle, final String pContent, final int pInputMode, final int pInputFlag, final int pReturnType, final int pMaxLength) { 
		Message msg = new Message();
		msg.what = Cocos2dxHandler.HANDLER_SHOW_EDITBOX_DIALOG;
		msg.obj = new Cocos2dxHandler.EditBoxMessage(pTitle, pContent, pInputMode, pInputFlag, pReturnType, pMaxLength);
		this.mHandler.sendMessage(msg);
	}
	
	@Override
	public void runOnGLThread(final Runnable pRunnable) {
		this.mGLSurfaceView.queueEvent(pRunnable);
	}
	
	@Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data)
    {
        for (OnActivityResultListener listener : Cocos2dxHelper.getOnActivityResultListeners()) {
            listener.onActivityResult(requestCode, resultCode, data);
        }

        super.onActivityResult(requestCode, resultCode, data);
    }


	protected FrameLayout mFrameLayout = null;
	protected LinearLayout ll_2 = null;
	// ===========================================================
	// Methods
	// ===========================================================
	public void init() {
		// FrameLayout
        ViewGroup.LayoutParams framelayout_params =
            new ViewGroup.LayoutParams(ViewGroup.LayoutParams.FILL_PARENT,
                                       ViewGroup.LayoutParams.FILL_PARENT);
        mFrameLayout = new FrameLayout(this);
        mFrameLayout.setLayoutParams(framelayout_params);

        // Cocos2dxEditText layout
        ViewGroup.LayoutParams edittext_layout_params =
            new ViewGroup.LayoutParams(ViewGroup.LayoutParams.FILL_PARENT,
                                       ViewGroup.LayoutParams.WRAP_CONTENT);
        Cocos2dxEditText edittext = new Cocos2dxEditText(this);
        edittext.setLayoutParams(edittext_layout_params);

        // ...add to FrameLayout
        mFrameLayout.addView(edittext);

        // Cocos2dxGLSurfaceView
        this.mGLSurfaceView = this.onCreateView();

        // ...add to FrameLayout
        mFrameLayout.addView(this.mGLSurfaceView);

        // Switch to supported OpenGL (ARGB888) mode on emulator
        if (isAndroidEmulator())
           this.mGLSurfaceView.setEGLConfigChooser(8 , 8, 8, 8, 16, 0);

        this.mGLSurfaceView.setCocos2dxRenderer(new Cocos2dxRenderer());
        this.mGLSurfaceView.setCocos2dxEditText(edittext);

        RelativeLayout ll_full=new RelativeLayout(this);
        LinearLayout ll_1=new LinearLayout(this);
        LinearLayout ll_2=new LinearLayout(this); 

        ViewGroup.LayoutParams framelayout_params2 =
                new ViewGroup.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT,
                                           ViewGroup.LayoutParams.MATCH_PARENT);
        ll_full.setLayoutParams(framelayout_params2);
        ll_1.setLayoutParams(new LayoutParams(LayoutParams.MATCH_PARENT, LayoutParams.WRAP_CONTENT));
        ll_1.setId(1);
        
        RelativeLayout.LayoutParams params = new RelativeLayout.LayoutParams(LayoutParams.FILL_PARENT, LayoutParams.FILL_PARENT);
        params.addRule(RelativeLayout.BELOW, ll_1.getId());
        ll_2.setLayoutParams(params);
       
        ll_1.addView(getBannerView());
        ll_2.addView(mFrameLayout);        

        ll_full.addView(ll_2);
        ll_full.addView(ll_1);    
                
        // Set framelayout as the content view
        setContentView(ll_full);
	}
	
	public abstract View getBannerView();
	
    public Cocos2dxGLSurfaceView onCreateView() {
    	return new Cocos2dxGLSurfaceView(this);
    }

   protected final static boolean isAndroidEmulator() {
      String model = Build.MODEL;
      Log.d(TAG, "model=" + model);
      String product = Build.PRODUCT;
      Log.d(TAG, "product=" + product);
      boolean isEmulator = false;
      if (product != null) {
         isEmulator = product.equals("sdk") || product.contains("_sdk") || product.contains("sdk_");
      }
      Log.d(TAG, "isEmulator=" + isEmulator);
      return isEmulator;
   }

	// ===========================================================
	// Inner and Anonymous Classes
	// ===========================================================
}
```
and change Activity to look something like this:
```
public class AppActivity extends Cocos2dxActivity {
	private AdView adView;
	private static final String AD_UNIT_ID = "asdfasdfasdf";	
	private static AppActivity _appActiviy;

    @Override
	protected void onCreate(Bundle savedInstanceState) {
    	super.onCreate(savedInstanceState);
    	
    	final TelephonyManager tm = (TelephonyManager)getBaseContext().getSystemService(Context.TELEPHONY_SERVICE);
		String deviceid = tm.getDeviceId();
		AdRequest adRequest = new AdRequest.Builder()
			.addTestDevice(AdRequest.DEVICE_ID_EMULATOR)
			.addTestDevice(deviceid)
			.build();
		
		adView.loadAd(adRequest);
        adView.setBackgroundColor(Color.BLACK);
        adView.setBackgroundColor(0);
        
        _appActiviy = this; 
    }
    
    @Override
    public View getBannerView() {
    	adView = new AdView(this);
		adView.setAdSize(AdSize.SMART_BANNER);
		adView.setAdUnitId(AD_UNIT_ID);
		
		return adView;
    }

    public static void hideAd() {
    	_appActiviy.runOnUiThread(new Runnable() {
    		@Override
    		public void run() {
    			if (_appActiviy.adView.isEnabled())
    				_appActiviy.adView.setEnabled(false);
    			if (_appActiviy.adView.getVisibility() != 4 )
    				_appActiviy.adView.setVisibility(View.INVISIBLE);
    		}
    	});
    }

    public static void showAd() {
    	_appActiviy.runOnUiThread(new Runnable() {
    		@Override
    		public void run() {	
    			if (!_appActiviy.adView.isEnabled())
    				_appActiviy.adView.setEnabled(true);
    			if (_appActiviy.adView.getVisibility() == 4 )
    				_appActiviy.adView.setVisibility(View.VISIBLE);	
    		}
    	});
    }

	@Override
	protected void onResume() {
		super.onResume();
		if (adView != null) {
			adView.resume();
		}
	}

	@Override
	protected void onPause() {
		if (adView != null) {
			adView.pause();
		}
		super.onPause();
	}

    @Override
    protected void onDestroy() {
    	adView.destroy();
        super.onDestroy();
    }
}
```
The main problem with this is that a cocos2d-x method such as `CCSize winSize = CCDirector::sharedDirector()->getWinSize()` will still get the size of the entire screen, not just the view/layout in which the game is running.  If the game math and sprite positioning is relative to winSize, then the above method of displaying banners will result in that math being inaccurate.

There are probably multiple ways to use the above method to display banners and fix the positioning math.  One way might be to use JNI to get the game layout size and position elements according to that.  There must be a similar method in iOS if we would want this to play nice across platforms.

Another completely different way to attack the problem would be to get the height of the banner and set the size of the game scene at runtime (would this logic take place in Java/Objective-C or C++?).

Links that helped me out:
* http://stackoverflow.com/questions/2305395/laying-out-views-in-relativelayout-programmatically
* http://discuss.cocos2d-x.org/t/cocos3-0-tutorial-integrate-admob-google-play-services-with-cocos2d-x-v3-0-final/12798
* http://discuss.cocos2d-x.org/t/admob-integration-with-cocos2d-x-for-android/3199/36