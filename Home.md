**- 学生在归属那个班级**

usermeta表中增加记录 meta_key=study_class, meta_value为对应的班级id

**- 老师负责那个班级**

usermeta表中增加记录 meta_key=teach_class, meta_value为对应的班级id

**- 增加 gb_class表 （班级表）**

id key

class_name 班级名称

class_tag 班级标签，唯一，区分班级

students_count 学生总数统计

**- 设置学生博客访问密码**

usermeta表中增加记录 meta_key=gb_visit_pwd