minSdkVersion Update To 15

use
 build.gradle
 implementation('com.wwxframe:widget_aar:0.0.1') {
        transitive = true
        exclude group: "com.android.support"
    }

project build.gradle
 
allprojects {
    repositories {
        
        maven { url "https://raw.githubusercontent.com/mvn-repo-aar/framework/master" }
        
        }
}
      
  MyImmersionBottomSheetDialog dialog = new MyImmersionBottomSheetDialog(activity);
       View view = getLayoutInflater().inflate(R.layout.activity_course_buy_alert_dialog, null);
        dialog.getWindow().addFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);
        dialog.setContentView(view);
        dialog.setCancelable(true);
        dialog.setCanceledOnTouchOutside(true);
        dialog.show();
//        ButterKnife.bind(view);
        dialog.setOnCancelListener(new DialogInterface.OnCancelListener() {
            @Override
            public void onCancel(DialogInterface dialog) {
                finish();
            }
        });
        findViewByID(view);