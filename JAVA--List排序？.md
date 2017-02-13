 Collections.sort(list, new Comparator<ToolPOJO>(){
			@Override
			public int compare(ToolPOJO arg0, ToolPOJO arg1) {
				 if(arg0.getCount()>arg1.getCount()){
			        return -1;
			    }else{
			        return 0;
			    }
			}	 
		 });
		return list;

# 方式二（推荐）
***
public class ToolPOJO implements  Comparable<ToolPOJO>{

	@Override
	public int compareTo(ToolPOJO arg0) {
		return arg0.getCount().compareTo(this.getCount());
	}

}


	 Collections.sort(list) ; 
