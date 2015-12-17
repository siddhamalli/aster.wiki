private void runSummReport(AppContext ctx, String path_table)  throws AppException{
        String getCount = "select count(*) from " + path_table;
     
        int totalCust = 0;
        int totalSSCust = 0;
        int totalNoTPCust = 0;
        int totalHmTPCust = 0;
        int totalSSOnlyTP =0;
        int dwTP = 0;
        int mwTP = 0;
        int maTP = 0;
        int ivrTP = 0;
        int totalHMTP = 0;
        int acssTP = 0;
        int storeTP = 0;
        int chatTP = 0;
        int totalSSTP = 0;
        int dwTP1 = 0;
        int mwTP1 = 0;
        int maTP1 = 0;
        int ivrTP1 = 0;
        try{
            ResultSet rs = ctx.runSelectQuery(getCount);
            if (rs.next()){
                totalCust = rs.getInt(1);
            }
            String getSSCount = "select count(*),sum(desktop_web_tp), sum(mobile_web_tp), sum(mobile_app_tp), sum(ivr_tp) from " + path_table + " where (desktop_web_tp > 0 or mobile_web_tp > 0 or mobile_app_tp > 0 or ivr_tp > 0) and (retail_tp = 0 and acss_tp = 0 and chat_tp = 0) ";
            ResultSet rs1 = ctx.runSelectQuery(getSSCount);
            if (rs1.next()){
                totalSSCust = rs1.getInt(1);
                dwTP = rs1.getInt(2);
                mwTP = rs1.getInt(3);
                maTP = rs1.getInt(4);
                ivrTP = rs1.getInt(5);
            }
            totalSSOnlyTP = dwTP + mwTP + maTP + ivrTP;
            
            String getNoTPCount = "select count(*) from " + path_table + " where all_tp = 0 ";
            ResultSet rs2 = ctx.runSelectQuery(getNoTPCount);
            if (rs2.next()){
                totalNoTPCust = rs2.getInt(1);
            }
           
            String getHmTPCount = "select count(*), sum(acss_tp), sum(retail_tp), sum(chat_tp), sum(desktop_web_tp), sum(mobile_web_tp), sum(mobile_app_tp), sum(ivr_tp) from " 
            	+ path_table + " where retail_tp > 0 or acss_tp > 0 or chat_tp > 0 ";
            ResultSet rs3 = ctx.runSelectQuery(getHmTPCount);
            if (rs3.next()){
                totalHmTPCust = rs3.getInt(1);
                acssTP = rs3.getInt(2);
                storeTP = rs3.getInt(3);
                chatTP = rs3.getInt(4);
                dwTP1 = rs3.getInt(2);
                mwTP1 = rs3.getInt(3);
                maTP1 = rs3.getInt(4);
                ivrTP1 = rs3.getInt(5);
            }
           totalHMTP = acssTP + storeTP + chatTP;
           totalSSTP = dwTP1 + mwTP1 + maTP1+ ivrTP1;
          
        }
        catch(SQLException ex){
        	throw new AppException(ex.getMessage());
        }
         
        String summary = "<b>Total customers: " + String.format("%,d", totalCust) +"</b><br><br><br>"
        + "<b>Self Serve only customers: " + String.format("%,d",totalSSCust) + " (" + (totalSSCust*100/totalCust) +"%)</b><br><br>"
        + "   Self Serve only touchpoints: " + String.format("%,d",totalSSOnlyTP) + " (Avg: " + String.format("%.2f", ((double)totalSSOnlyTP/(double)totalSSCust)) + ") <br>"
        + "     - desktop web touchpoints: " + String.format("%,d",dwTP) + " (" + (dwTP*100/totalSSOnlyTP) +"%)<br>"
        + "     - mobile web touchpoints: " + String.format("%,d",mwTP) + " (" + (mwTP*100/totalSSOnlyTP) +"%)<br>"
        + "     - mobile app touchpoints: " + String.format("%,d",maTP) + " (" + (maTP*100/totalSSOnlyTP) +"%)<br>"
        + "     - ivr touchpoints: " + String.format("%,d",ivrTP) + " (" + (ivrTP*100/totalSSOnlyTP) +"%)<br><br><br>"
        + "<b>Customers with no prior touchpoints: " + String.format("%,d",totalNoTPCust) +" (" + (totalNoTPCust*100/totalCust) +"%)</b><br><br><br>"
        + "<b>Customers with at least one human touchpoint: " + String.format("%,d",totalHmTPCust) + " (" + (totalHmTPCust*100/totalCust) +"%)</b><br><br>"
        + "   Human touchpoints: " + String.format("%,d",totalHMTP) + " (Avg: " +  String.format("%.2f", ((double)totalHMTP/(double)totalHmTPCust)) + ") <br>"
        + "     - ACSS touchpoints: " + String.format("%,d",acssTP) + " (" + ( acssTP*100/totalHMTP) +"%)<br>"
        + "     - Store touchpoints: " + String.format("%,d",storeTP) + " (" + ( storeTP*100/totalHMTP) +"%)<br>"
        + "     - Chat touchpoints: " + String.format("%,d",chatTP) + " (" + ( chatTP*100/totalHMTP) +"%)<br><br>"
        + "   Self serve touchpoints for customers who also had human touchpoints: " + String.format("%,d",totalSSTP) + " (Avg: " +  String.format("%.2f", ((double)totalSSTP/(double)totalHmTPCust)) + ")<br>"
        + "     - desktop web touchpoints: " + String.format("%,d",dwTP1) + " (" + ( dwTP1*100/totalSSTP) +"%)<br>"
        + "     - mobile web touchpoints: " + String.format("%,d",mwTP1) + " (" + ( mwTP1*100/totalSSTP) +"%)<br>"
        + "     - mobile app touchpoints: " + String.format("%,d",maTP1) + " (" + ( maTP1*100/totalSSTP) +"%)<br>"
        + "     - ivr touchpoints: " + String.format("%,d",ivrTP1) + " (" + ( ivrTP1*100/totalSSTP) +"%)";
         if (!summary.isEmpty()){
         	String tableName = ctx.getTable("app_center_visualizations").getActualTableName();
         	ctx.logInfo("!viz table  " + tableName);
        	String textViz = "insert into " + ctx.getTable("app_center_visualizations").getActualTableName() 
        		+" (json) values ("
        		+ "'" + summary + "');"; 
        	//ctx.logInfo("textVizQuery " + textViz);
        	ctx.runSqlStatement(textViz);
        }
        
    }