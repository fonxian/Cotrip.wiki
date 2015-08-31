##Cotrip系统##
###系统介绍###
系统设计的目的：分享会议信息，方便会议管理，使参与某项会议出发地和目的地相同的用户可以选择相同的出行方式一起出行
系统使用方法：会议组织者可发布一项会议信息，用户（参会人员）可选择加入会议，并针对于加入的会议发布出行计划，或响应其他人的出行计划，通过线下交流可协商一同参加会议

###数据库设计###
事务实现的代码
```
public static void executeUpdate(String[] sql, String[][] parameters) {

		try {
			ct = DBFactory.getConnection();
			ct.setAutoCommit(false);

			int i = 0;
			while (i < sql.length) {

				ps = ct.prepareStatement(sql[i]);
				if (parameters != null && parameters[i] != null) {
					for (int j = 0; j < parameters[i].length; j++) {
						ps.setString(j + 1, parameters[i][j]);
					}
				}
				ps.executeUpdate();
				i++;
			}
			ct.commit();
		} catch (Exception e) {
			e.printStackTrace();
			try { // 回滚事务
				ct.rollback();
			} catch (SQLException e1) {
				e1.printStackTrace();
			}
			throw new RuntimeException(e.getMessage());
		} finally {
			DBFactory.close(ct, ps, rs);
		}
	}
```

