
# 프래그먼트 관계

<br/>


![Fragment 관계](https://user-images.githubusercontent.com/53536205/161798931-89b2cad3-06c7-49e6-88a6-5fb6db163480.png)

<br/>

<br/>

## 1. Fragment를 관리하는 Fragment를 만들자.
<br/>

저는 앱의 기능을 크게 **달력, 과목, 기록** 3 가지로 분류하였습니다.


이 3 가지의 기능을 Fragment로 만들고, 이 Fragment 간의 이동 방법은 BottomNavigationView가 적절하다고 생각했습니다.

그리고 이 Fragment 들을 관리하는 Fragment를 만드는 것을 기획했고, 그것이 [NavigationFragment](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/java/com/moony/mvvmstudyrecordapp/ui/NavigationFragment.kt)  입니다.

레이아웃은 간단하게 BottomNavigationView와 Fragment 가 들어 갈 FragmentContainer를 만들었습니다.

<br/>
<br/>

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    android:clickable="true"
    android:focusable="true"
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >

    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/fragment_navigation_container"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@id/fragment_navigation_navi"

        />
    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/fragment_navigation_navi"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:menu="@menu/menu_bottom_navigation"
        app:itemIconTint="@drawable/menu_select_color"
        app:itemTextColor="@drawable/menu_select_color"
        />


</androidx.constraintlayout.widget.ConstraintLayout>

```
<br/>

<br/>

## 2. 열었던 Fragment는 상태가 바뀌지 않아야 한다.

<br/>

사용자가 Fragment를 바꾸면, 전에 있던 Fragment의 상태를 유지하고 싶었습니다.

또한 BottomNavigationView를 클릭할 때마다 replace로 매번 Fragment를 생성하고 소멸 시키면 낭비라고 생각하였습니다.

그렇기 때문에 Fragment를 replace 로 Destroy 하지 않고 단순히 add 시켜 Instance가 파괴되지 않게 하였습니다.

add를 하면 여러 Fragment가 한번에 보일 수 있기 때문에, 사용자가 보고 싶은 Fragment만 보이게 show, 나머지는 hide 하였습니다.

이렇게 사용자는 자신이 원하는 Fragment만 볼 수 있습니다.

<br/>

<br/>

```kotlin
private fun changeFragment(tags:FragmentTags){

    childFragmentManager.commit {

        //사용자가 원하는 Fragment를 tag로 받고, 그것이 존재하는지 찾는다.
        var targetFragment=childFragmentManager.findFragmentByTag(tags.fragment_tag)

        targetFragment?:run{
            //프래그먼트가 단 한 개도 생성되지 않았을 경우, ScheduleFragment를 기본으로 생성한다.
            targetFragment=ScheduleFragment()
            //Fragment add
            add(R.id.fragment_navigation_container,createFragment(tags),tags.fragment_tag)

        }

        //단순히 show, hide로 사용자가 원하는 Fragment만 보이게 만든다.
        show(targetFragment!!)

        //filterNot으로 show 한 Fragment(사용자가 요청한 Fragment)만 건너 뛰고, 나머지 Fragment들은 hide 한다.
        FragmentTags.values()
            .filterNot { it==tags }
            .forEach { type->
                childFragmentManager.findFragmentByTag(type.fragment_tag)?.let{
                    hide(it)
                }
            }

    }


}

    private fun createFragment(tags:FragmentTags):Fragment{
        return when(tags){
            FragmentTags.PAGE_SCHEDULE -> ScheduleFragment()
            FragmentTags.PAGE_SUBJECT_LIST->SubjectListFragment()
            FragmentTags.PAGE_RECORD_LIST->RecordListFragment()


            else -> throw IllegalArgumentException("bottom navi view not found: fragment tag")
        }
    }
``` 

<br/>

<br/>

## 3. 화면을 회전해도 선택된 Fragment는 유지되어야 한다.

<br/>

사용자가 화면을 회전 시키면, Activity, Fragment 들은 onCreate를 다시 호출하여 화면을 새로 그립니다.

이렇게 되면 Navigation Fragment도 새로 그리게 되어, BottomNavigationView의 초기 값인 맨 첫 번째 버튼이 눌린 채로 다시 시작됩니다.

따라서 Fragment, Activity의 생명 주기들과 상관 없고, 같이 Instance가 파괴 되는 ViewModel에 현재 어느 버튼이 눌려 있는지 LiveData를 이용하여 저장하였습니다.

<br/>

<br/>

in [Fragment](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/java/com/moony/mvvmstudyrecordapp/ui/NavigationFragment.kt)

```kotlin

//네비게이션이 클릭되면 클릭된 버튼의 Id를 저장해 놓는다.

binding.fragmentNavigationNavi.setOnItemSelectedListener {
    navViewModel.setCurrentPage(it.itemId)

    }
        
//저장된 id를 관찰하여, id가 바뀌면(사용자가 클릭하면) Fragment를 전환한다.

navViewModel.currentPageTag.observe(viewLifecycleOwner){ it ->
    binding.fragmentNavigationNavi.selectedItemId
    changeFragment(it)

}
```

<br/>

<br/>

in [ViewModel](https://github.com/Moony-H/MVVMStudyRecordApp/blob/master/app/src/main/java/com/moony/mvvmstudyrecordapp/viewModels/NavigationViewModel.kt)

```kotlin
class NavigationViewModel:ViewModel() {
    private val _currentPageTag=MutableLiveData(FragmentTags.PAGE_SCHEDULE)
    val currentPageTag: LiveData<FragmentTags>
        get()=_currentPageTag




    fun setCurrentPage(menuItemId:Int):Boolean{
        val pageTag=getPageTag(menuItemId)
        changeCurrentPage(pageTag)
        return true

    }
    private fun getPageTag(page_num:Int):FragmentTags{
        return when(page_num){
            R.id.item_page_schedule-> FragmentTags.PAGE_SCHEDULE
            R.id.item_page_subject-> FragmentTags.PAGE_SUBJECT_LIST
            R.id.item_page_record-> FragmentTags.PAGE_RECORD_LIST
            else -> throw IllegalArgumentException("bottom navi view not found: fragment tag")
        }

    }

    private fun changeCurrentPage(pageType: FragmentTags) {
        if (_currentPageTag.value == pageType)
            return

        _currentPageTag.value = pageType
    }

    override fun onCleared() {
        super.onCleared()
    }

}
```

<br/>

<br/>

## 4. 결과

<br/>

<br/>

![rotate](https://user-images.githubusercontent.com/53536205/161815341-af246f0c-b8d6-4f4c-a498-e8224212541d.gif)

