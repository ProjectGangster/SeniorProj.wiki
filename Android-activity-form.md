Init activity form

        @Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
	}
	
	@Override
	protected void onResume() {
	    super.onResume();
	    
	}
	
	@Override
	protected void onPause() {
		 super.onPause();
	    
	}

	@Override
	protected void onStop() {
	   super.onStop();
	}
	  
	@Override
	protected void onDestroy() {
		super.onDestroy();
		
	}

        @Override
	protected void onActivityResult(int requestCode, int resultCode, Intent intentFromAnother){
		    super.onActivityResult(requestCode, resultCode, intentFromAnother);
			
			//get parameters from the NewWayPoint activity when create a new waypoint point
		    if(requestCode == NEW_WAYPOINT && resultCode == RESULT_OK){
                        //do sth
                    }
        }
	
	@Override
	public boolean onCreateOptionsMenu(Menu menu) {
		// Inflate the menu; this adds items to the action bar if it is present.
		getMenuInflater().inflate(R.menu.main, menu);
		return true;
	}

	@Override
	public boolean onOptionsItemSelected(MenuItem item) {
		// Handle action bar item clicks here. The action bar will
		// automatically handle clicks on the Home/Up button, so long
		// as you specify a parent activity in AndroidManifest.xml.
		switch (item.getItemId()) {
		case R.id.action_settings:
			
			finish();
			break;
		default:
			return super.onOptionsItemSelected(item);
		}
		return false;
	}