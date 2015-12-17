private void runSummReport(AppContext ctx, String path_table)  throws AppException{
        String getCount = "select count(*) from " + path_table;