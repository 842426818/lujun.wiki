package com.example.smartimageview;

import java.io.InputStream;
import java.net.HttpURLConnection;
import java.net.URL;

import android.content.Context;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.os.Handler;
import android.os.Message;
import android.util.AttributeSet;
import android.widget.ImageView;

public class MySmartImageView extends ImageView {
	
	private Handler handler=new Handler() {
		public void handleMessage(android.os.Message msg) {
			Bitmap bitmap=(Bitmap) msg.obj;
			
			MySmartImageView.this.setImageBitmap(bitmap);
		};
		
		
	};
	
	
	public MySmartImageView(Context context, AttributeSet attrs, int defStyleAttr) {
		super(context, attrs, defStyleAttr);
		// TODO 自动生成的构造函数存根
	}

	public MySmartImageView(Context context, AttributeSet attrs) {
		super(context, attrs);
		// TODO 自动生成的构造函数存根
	}

	public MySmartImageView(Context context) {
		super(context);
		// TODO 自动生成的构造函数存根
	}

	public void setImageUrl(final String url) {
		new Thread() {
			public void run() {

				try {
					URL url2 = new URL(url);
					HttpURLConnection hc = (HttpURLConnection) url2.openConnection();
					hc.setRequestMethod("GET");
					hc.setConnectTimeout(5000);
					int rc = hc.getResponseCode();
					if (rc == 200) {
						InputStream in = hc.getInputStream();
						
						Bitmap bitmap=BitmapFactory.decodeStream(in);
						Message msg = Message.obtain();
						msg.obj=bitmap;
						handler.sendMessage(msg);
					}				
				} catch (Exception e) {
					// TODO: handle exception
				}
				
			};

		}.start();

	}

}
