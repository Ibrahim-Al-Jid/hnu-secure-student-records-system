# التقرير التقني لنظام SRMS

[English](report.md) | **العربية**

التوثيق التقني لنظام إدارة سجلات الطلاب الآمن (SRMS)، مشروع في أمان قواعد البيانات في جامعة حلوان الوطنية. تمت مراجعة هذا التقرير على `sql/srms_db.sql` والتطبيق في `src/`.

## 1. نظرة عامة

يجمع SRMS بين واجهة Python Tkinter الرسومية وقاعدة بيانات Microsoft SQL Server. كل المنطق الحساس يُنفَّذ داخل قاعدة البيانات، والواجهة للعرض فقط ولا تحتوي أي منطق أمني.

المسؤوليات داخل SQL Server:

- المصادقة
- التفويض
- سرية البيانات
- سلامة البيانات
- التدقيق

## 2. نماذج الأمان

يجمع النظام خمسة نماذج متكاملة، كل واحد يغطي جانبًا مختلفًا.

### 2.1 المصادقة

- تسجيل الدخول يتم بالكامل داخل SQL Server عبر `sp_User_Login`.
- كلمات المرور لا تُخزَّن كنص صريح، بل كقيمة تجزئة `HASHBYTES('SHA2_256', ...)`.
- مقارنة التجزئة تتم داخل SQL Server.
- عند النجاح تُرجع القاعدة اسم المستخدم والدور ومستوى التصريح.

التطبيق لا يتحقق من كلمة المرور محليًا أبدًا.

### 2.2 التحكم في الوصول بالأدوار (RBAC)

- لكل مستخدم دور واحد: `Admin` أو `Instructor` أو `TA` أو `Student` أو `Guestrole`.
- ترتيب الأدوار من جدول `RBAC_RANK` (Guestrole 1، Student 2، TA 3، Instructor 4، Admin 5).
- `sp_CheckAccess` هي نقطة التنفيذ الوحيدة، وتقبل قائمة أدوار محددة أو حدًا أدنى حسب الرتبة.
- الوصول المباشر للجداول ممنوع (`DENY SELECT, INSERT, UPDATE, DELETE`) على كل الأدوار وكل الجداول. الأدوار تنفّذ إجراءات مخزنة وتقرأ Views فقط.

### 2.3 التحكم الإلزامي في الوصول (MLS، نموذج Bell-LaPadula)

للمستخدمين وللبيانات مستوى تصريح من 1 إلى 5.

| المستوى | المعنى | الفاعل المعتاد |
|------:|---------|-----------------|
| 1 | غير مصنّف (عام) | زائر |
| 2 | سري عادي (بيانات الطلاب) | طالب |
| 3 | سري (الدرجات والحضور) | معيد |
| 4 | مدرّس / مصرّح | مدرّس |
| 5 | إداري | مدير |

القواعد المطبقة في `sp_CheckAccess`:

- **لا قراءة لأعلى.** تُرفض القراءة إذا كان تصريح المستخدم أقل من مستوى البيانات.
- **لا كتابة لأسفل.** تُرفض الكتابة إذا كان تصريح المستخدم أعلى من مستوى البيانات.

ده بيمنع تسريب البيانات حتى بين الأدوار الصحيحة.

### 2.4 حماية البيانات بالتشفير

التشفير يعتمد على تسلسل SQL Server: مفتاح رئيسي للقاعدة، شهادة (`SRMSCert`)، ومفتاح متماثل AES-256 (`SRMSSymmetricKey`).

المشفَّر بـ `EncryptByKey`:

- أرقام هواتف الطلاب (`EncryptedPhone`)
- الدرجات (`EncryptedGradeValue`)
- نسخة من اسم المستخدم (`EncryptedUsername`)

اسم المستخدم العادي يبقى في `USERS` كمفتاح أساسي، فالأسماء غير مخفية عن القاعدة نفسها. التشفير وفك التشفير يتمان داخل الإجراءات المخزنة فقط، وليس في الواجهة.

### 2.5 التدقيق والمساءلة

- الإجراءات الحساسة والإدارية تُسجَّل بواسطة `sp_LogAction`.
- السجلات تُخزَّن في جدول `LOGS`.
- يقرأها المدير عبر الـ View للقراءة فقط `vw_Admin_Logs`.

## 3. الأدوار

| الدور | يقدر | لا يقدر |
|------|--------|-----------|
| Admin | إدارة المستخدمين والأدوار والمقررات والتعيينات، قبول أو رفض طلبات الأدوار، قراءة سجلات التدقيق | تعديل السجلات |
| Instructor | عرض مقرراته وطلابها وحضورها، حفظ وعرض وحذف الدرجات، عرض إحصاءات مجمّعة آمنة | الوصول لمقررات غير معيّن عليها |
| TA | عرض المقررات والطلاب المعيّن عليهم، تسجيل وتعديل وحذف الحضور | الوصول للدرجات |
| Student | عرض ملفه ومقرراته ودرجاته وحضوره، تعديل رقم هاتفه، تقديم طلب ترقية دور | رؤية بيانات طلاب آخرين |
| Guestrole | عرض معلومات المقررات العامة (المستوى 1) | رؤية أي بيانات خاصة |

## 4. الإجراءات المخزنة

كل عمليات البيانات تمر عبر إجراءات مخزنة. المجموعات التالية هي الإجراءات العامة في `sql/srms_db.sql`، ومستبعد منها الإجراءات المساعدة الداخلية (`sp__Ensure*` و`sp__GetCurrentStudentID` و`sp_Key_Open` و`sp_Key_Close`).

**المصادقة والوصول:** `sp_User_Login`, `sp_CheckAccess`, `sp_LogAction`

**المستخدمون:** `sp_User_Register`, `sp_Admin_CreateUser`, `sp_User_UpdateRole`, `sp_User_UpdatePassword`, `sp_User_Delete`, `sp_User_GetAll`

**المقررات:** `sp_Admin_CreateCourse`, `sp_Admin_UpdateCourse`, `sp_Admin_DeleteCourse`, `sp_Admin_GetCourses`, `sp_Get_PublicCourses`

**التعيينات والتسجيل:** `sp_Admin_AssignInstructorToCourse`, `sp_Admin_UnassignInstructorFromCourse`, `sp_Admin_AssignTAtoCourse`, `sp_Admin_UnassignTAFromCourse`, `sp_Admin_EnrollStudentInCourse`, `sp_Admin_RemoveEnrollment`, `sp_Admin_GetInstructors`, `sp_Admin_GetTAs`, `sp_Admin_GetStudents`, `sp_Admin_GetInstructorAssignments`, `sp_Admin_GetTAAssignments`

**المدرّس:** `sp_Instructor_ViewProfile`, `sp_Instructor_UpdateProfile`, `sp_Instructor_ViewCourses`, `sp_Instructor_GetMyCourses`, `sp_Instructor_ViewStudentsByCourse`, `sp_Instructor_GetMyStudentsByCourse_UI`, `sp_Instructor_GetMyTAsByCourse`, `sp_Instructor_SaveGrade`, `sp_Instructor_GetGrade`, `sp_Instructor_DeleteGrade`, `sp_Instructor_ViewGradesByCourse`, `sp_Instructor_ViewAttendanceByCourse`, `sp_Get_AvgGrade_Safe`

**المعيد:** `sp_TA_ViewCourses`, `sp_TA_ViewStudentsByCourse`, `sp_TA_ViewAttendance`, `sp_TA_RecordAttendance`, `sp_TA_UpdateAttendance`, `sp_TA_DeleteAttendance`

**الطالب:** `sp_Student_ViewProfile`, `sp_Student_UpdateOwnPhone`, `sp_Student_ViewCourses`, `sp_Student_ViewGrades`, `sp_Student_ViewAttendance`

**طلبات الأدوار:** `sp_RoleRequest_Submit`, `sp_RoleRequest_GetMy`, `sp_RoleRequest_GetPending`, `sp_RoleRequest_Approve`, `sp_RoleRequest_Deny`

## 5. الـ Views

الـ Views تعطي وصولًا محكومًا للقراءة فقط لبيانات مفلترة أو مفكوكة التشفير. أمثلة:

- `vw_Admin_Logs` و`vw_Admin_Users` و`vw_Admin_Courses` و`vw_Admin_RoleRequests`: شاشات المدير.
- `vw_Student_Self` و`vw_Student_Courses` و`vw_Student_Grades` و`vw_Student_Attendance`: بيانات الطالب نفسه.
- `vw_Instructor_*` و`vw_TA_*`: بيانات محصورة في المقررات المعيّن عليها.
- `vw_Course_Public`: معلومات المقررات من المستوى 1 للزوار.
- `vw_Grades_GroupSize_Safe` و`vw_Attendance_Aggregate_Safe`: تجميعات تخفي المجموعات الصغيرة.
- `vw_MLS_Levels` و`vw_Security_Matrix`: Views مرجعية لنموذج الأمان.

## 6. مخطط قاعدة البيانات

| الجدول | الغرض |
|-------|---------|
| `USERS` | الحسابات مع الدور والتصريح وربط بسجل الطالب أو المدرّس أو المعيد |
| `STUDENT` | بيانات الطالب، ومنها الهاتف المشفّر |
| `INSTRUCTOR` | بيانات المدرّس |
| `TA` | بيانات المعيد |
| `COURSE` | بيانات المقرر ومستوى تصنيفه |
| `GRADES` | الدرجات المشفّرة لكل طالب ومقرر |
| `ATTENDANCE` | سجلات الحضور |
| `COURSE_STUDENT` | تسجيل الطلاب في المقررات |
| `INSTRUCTOR_COURSE` | تعيين المدرّس على المقرر |
| `TA_COURSE` | تعيين المعيد على المقرر |
| `ROLE_REQUESTS` | طلبات ترقية الدور |
| `LOGS` | سجل التدقيق |
| `RBAC_RANK` | ترتيب الأدوار |

مبادئ التصميم:

- حذف ناعم (`IsDeleted`) بدل الحذف الفعلي
- تشفير الخصائص الحساسة
- سلامة المفاتيح الأجنبية وقيود التحقق
- تحكم مركزي في الوصول
- فصل واضح للمهام

## 7. لقطات الشاشة

الشاشات التالية هي جانب المدير في التطبيق، وتوضح أن كل الإجراءات تمر عبر إجراءات مخزنة وأن الإجراءات الحساسة تُسجَّل.

### 7.1 لوحة تحكم المدير

![قائمة لوحة المدير](img/admin-menu.png)

لوحة التحكم الرئيسية متاحة لدور Admin فقط (تصريح 5). منها يدير المدير المستخدمين وطلبات الأدوار والمقررات والتعيينات، ويفتح السجلات للقراءة فقط.

### 7.2 إدارة المستخدمين

![مستخدمو النظام](img/users.png)

كل الحسابات مع أدوارها ومستوى التصريح. يقدر المدير يضيف مستخدمين ويغيّر الأدوار ويحذف. كل عملية تمر عبر إجراء مخزن فيتم تطبيق RBAC داخل القاعدة.

### 7.3 طلبات ترقية الأدوار

![طلبات الأدوار](img/role-requests.png)

الطلبات المعلّقة المقدمة من الطلاب. يقبل المدير أو يرفض كل طلب. معالجة الطلب تحدّث دور المستخدم وحالة الطلب وتكتب سجل تدقيق، وده بيمنع تصعيد الصلاحيات.

### 7.4 تعيين المدرّسين

![تعيين أو إلغاء تعيين مدرّس](img/assign-instructor.png)

يعيّن المدير المدرّسين على المقررات أو يلغي التعيين. القاعدة تتحقق أن المدير فقط هو من يغيّر التعيينات وأن المقرر صالح.

### 7.5 سجلات التدقيق

![سجلات النظام](img/audit-logs.png)

سجل للقراءة فقط فيه اسم المستخدم والإجراء والتفاصيل والتوقيت. تُنشأ الإدخالات تلقائيًا للعمليات الحساسة مثل التسجيل وتغيير الأدوار والتعيينات، ولا يقرؤها إلا المدير.

## 8. الخلاصة

- الوصول محكوم بالدور وبمستوى التصريح.
- العمليات الحساسة تُنفَّذ في قاعدة البيانات وليس في الواجهة.
- الخصائص الحساسة مشفّرة بـ AES-256.
- الإجراءات الحرجة مُدقَّقة.
