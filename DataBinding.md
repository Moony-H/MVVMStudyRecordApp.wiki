이 글은 데이터 바인딩을 어떻게 사용했는지에 대한 글 입니다.

<br/>

## 1. 기본 사용(단방향 데이터 바인딩)

<br/>

<br/>

데이터 바인딩은 view를 그리는 xml에서 직접 데이터를 관찰할 수 있는 기능입니다.

MVVM 아키텍처로 구현하기 위해 Activity나 Fragment에서 관리해야 할 데이터 관찰을 조금 더 쉽게 할 수 있고,

코드의 양을 많이 줄여 Activity나 Fragment를 가볍게 만들 수 있을 것 같아 Data binding을 적극 활용하였습니다.

Data binding을 사용하는 대부분의 xml은 viewModel의 live data의 데이터의 변화를 관찰합니다.

<br/>

<br/>


예시) [fragment_subject_detail.xml](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/res/layout/fragment_subject_detail.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<layout
    android:clickable="true"
    android:focusable="true"
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    >
    <data>
        <variable
            name="vm"
            type="com.moony.mvvmstudyrecordapp.viewModels.SubjectListViewModel" />
    </data>
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@drawable/base_square"
        >
        <androidx.cardview.widget.CardView
            android:id="@+id/fragment_subject_detail_card_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:layout_margin="15dp"
            app:cardCornerRadius="50dp"
            app:cardBackgroundColor="@{vm.selectedSubjectDetail.color_int}"
            >

            <androidx.constraintlayout.widget.ConstraintLayout
                android:id="@+id/fragment_subject_detail_sub_layout"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                app:layout_constraintLeft_toLeftOf="parent"
                app:layout_constraintRight_toRightOf="parent"
                app:layout_constraintTop_toTopOf="parent"
                app:layout_constraintBottom_toBottomOf="parent"
                android:layout_margin="@dimen/fragment_subject_detail_sub_layout_margin_all"
                android:background="@drawable/rectangle_round"
                >
                <TextView
                    android:id="@+id/fragment_subject_detail_name"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    app:layout_constraintTop_toTopOf="parent"
                    app:layout_constraintLeft_toLeftOf="parent"
                    android:layout_marginTop="20dp"
                    android:layout_marginLeft="27dp"
                    android:layout_marginStart="27dp"
                    android:text="@{vm.selectedSubjectDetail.name}"
                    android:ellipsize="end"
                    android:maxLines="1"
                    android:textStyle="bold"
                    android:textSize="@dimen/fragment_subject_detail_and_name_text_size"
                    />



                <!-- 중략 -->



                <TextView
                    android:id="@+id/fragment_subject_detail_memo_text"
                    android:layout_width="0dp"
                    android:layout_height="200dp"
                    app:layout_constraintLeft_toLeftOf="@id/fragment_subject_detail_name"
                    app:layout_constraintRight_toRightOf="@id/fragment_subject_detail_records_recycler_view"
                    app:layout_constraintBottom_toBottomOf="parent"
                    android:layout_marginTop="10dp"
                    android:layout_marginBottom="30dp"
                    android:background="@color/white"
                    android:text="@{vm.selectedSubjectDetail.memo}"
                    />
            </androidx.constraintlayout.widget.ConstraintLayout>


        </androidx.cardview.widget.CardView>
    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```

<br/>

<br/>

## 2. 양방향 데이터 바인딩

<br/>

<br/>

[SubjectAddFragment](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/java/com/moony/mvvmstudyrecordapp/ui/SubjectAddFragment.kt)나 [RecordAddFragment](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/java/com/moony/mvvmstudyrecordapp/ui/RecordAddFragment.kt) 등 데이터를 저장하기 위해서는 사용자의 입력 값을 받아야 합니다.

사용자의 입력 값을 받은 후에는 ViewModel의 live data에 이를 반영해야 합니다.

Fragment의 안에 이러한 코드를 집어 넣게 되면, 위와 마찬가지로 무거워 지고 보일러플레이트 코드가 많아지게 됩니다.

따라서 "@={}" 로 양방향 데이터 바인딩을 사용하여 사용자의 입력을 그대로 ViewModel의 live data에 반영합니다.

<br/>

<br/>

예시) [fragment_subject_add](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/res/layout/fragment_subject_add.xml)
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout
    android:clickable="true"
    android:focusable="true"
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    >
    <data>
        <variable
            name="viewModel"
            type="com.moony.mvvmstudyrecordapp.viewModels.SubjectAddViewModel" />
        <import type="com.moony.mvvmstudyrecordapp.util.StringIntConverter"/>
    </data>
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@drawable/base_square"
        >



        <!-- 중략 -->



                <!-- 양뱡향 데이터 바인딩 사용 -->

                <EditText
                    android:id="@+id/fragment_subject_add_name"
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    app:layout_constraintTop_toTopOf="parent"
                    app:layout_constraintLeft_toLeftOf="parent"
                    app:layout_constraintRight_toLeftOf="@id/fragment_subject_add_save_button"
                    android:layout_marginTop="20dp"
                    android:layout_marginLeft="27dp"
                    android:layout_marginStart="27dp"
                    android:layout_marginRight="20dp"
                    android:layout_marginEnd="20dp"
                    android:hint="과목 이름"
                    android:textStyle="bold"
                    android:textSize="@dimen/fragment_subject_detail_and_name_text_size"

                    android:text="@={viewModel.currentSubject.name}"
                    android:maxLines="1"
                    />
     


                <!-- 중략 -->



                <RatingBar
                    android:id="@+id/fragment_subject_add_rating"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    app:layout_constraintTop_toBottomOf="@id/fragment_subject_add_name"
                    app:layout_constraintLeft_toLeftOf="@id/fragment_subject_add_name"
                    android:numStars="5"
                    android:rating="@={viewModel.currentSubject.importance}"
                    style="@style/Widget.AppCompat.RatingBar.Indicator"
                    android:stepSize="0.5"

                    android:progressTint="@color/yellow"
                    android:secondaryProgressTint="@color/yellow"
                    android:isIndicator="false"
                    />
                

                <!-- 중략 -->


                <EditText
                    android:id="@+id/fragment_subject_add_memo_edit_text"
                    android:layout_width="0dp"
                    android:layout_height="0dp"
                    android:gravity="top"
                    app:layout_constraintTop_toBottomOf="@id/fragment_subject_add_memo_text_view"
                    app:layout_constraintLeft_toLeftOf="@id/fragment_subject_add_name"
                    app:layout_constraintRight_toRightOf="parent"
                    app:layout_constraintBottom_toBottomOf="parent"
                    android:layout_marginTop="10dp"
                    android:layout_marginBottom="30dp"
                    android:layout_marginRight="27dp"
                    android:layout_marginEnd="27dp"
                    android:background="@color/white"
                    android:text="@={viewModel.currentSubject.memo}"
                    android:scrollbars="vertical"
                    />
            </androidx.constraintlayout.widget.ConstraintLayout>
        </androidx.cardview.widget.CardView>
    </androidx.constraintlayout.widget.ConstraintLayout>

</layout>
```

<br/>

<br/>

## 3. 양방향 데이터 바인딩 중 타입이 맞지 않는 경우

<br/>

<br/>

간혹 양방향 데이터 바인딩을 사용할 때, 데이터 타입이 맞지 않는 경우가 있습니다.

예를 들어, EditText의 입력 값은 String 인데,

inputType="number" 속성을 사용하여 사용자에게 숫자를 받을 때

int로 저장해야 하는 경우가 생깁니다.

이럴 때는 직접 Converter를 구현하여 이를 해결했습니다.

<br/>

<br/>

[StringIntConverter](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/java/com/moony/mvvmstudyrecordapp/util/StringIntConverter.kt)
```kotlin
import androidx.databinding.InverseMethod

object StringIntConverter {
    @InverseMethod("stringToInt")
    @JvmStatic fun intToString(
        value: Int
    ): String {

        return value.toString()
    }


    @JvmStatic fun stringToInt(
        value: String
    ): Int {
        if(value.isEmpty())
            return 0
        return value.toInt()
    }
}
```

<br/>

<br/>

위와 같이 converter를 사용하는 방법은 아래와 같습니다.

* **클래스는 반드시 Object 이어야 합니다.**

* **메소드는 @JvmStatic을 사용하여 compiler에게 이 메소드를 java로 바꿀 때, static 임을 명시해야 합니다.**

* **@InverseMethod()는 양방향 데이터 바인딩 중, 사용자의 입력(xml)에서 ViewModel에게 데이터를 보낼 때 사용되는 메소드를 이름으로 명시합니다.**

이렇게 바꾸고 싶은 type으로 명시한 class를 xml의 data 에 import 합니다.

<br/>

<br/>

예시) [fragment_subject_add](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/res/layout/fragment_subject_add.xml)

```xml
<layout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    >
    <data>
        <variable
            name="viewModel"
            type="com.moony.mvvmstudyrecordapp.viewModels.SubjectAddViewModel" />
        
        <!-- 위에서 만든 StringIntConverter를 import -->

        <import type="com.moony.mvvmstudyrecordapp.util.StringIntConverter"/>
    </data>
</layout>
```

<br/>

<br/>


그 다음 사용할 곳에 StringIntConverter를 호출하여 데이터 타입을 변경합니다.

<br/>

<br/>

예시) [fragment_subject_add](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/res/layout/fragment_subject_add.xml)

```xml
<EditText
    android:id="@+id/fragment_subject_add_progress_edit_text"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    app:layout_constraintLeft_toRightOf="@id/fragment_subject_add_progress_text"
    app:layout_constraintRight_toRightOf="parent"
    android:textSize="20sp"
    app:layout_constraintBottom_toBottomOf="@id/fragment_subject_add_progress_text"
    app:layout_constraintTop_toTopOf="@id/fragment_subject_add_progress_text"
    android:layout_marginLeft="15dp"
    android:layout_marginStart="15dp"
    android:layout_marginRight="50dp"
    android:hint="숫자"
    android:textStyle="bold"
    android:inputType="number"
    android:maxLength="4"
    android:text="@={StringIntConverter.intToString(viewModel.currentSubject.progress_rate_max)}"
/>

```

<br/>

<br/>

위와 같은 방법은 안드로이드 공식 문서 [양방향 데이터 결합](https://developer.android.com/topic/libraries/data-binding/two-way?hl=ko)을 참고하여 만들었습니다.


<br/>

<br/>

<br/>

<br/>