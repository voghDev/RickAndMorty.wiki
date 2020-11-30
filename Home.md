# Live templates

Some quick Live templates that can be used for this project

### BaseActivity

```
import android.app.Activity
import android.content.Intent
import androidx.lifecycle.Observer
import com.devengo.presentation.R
import com.devengo.presentation.views.base.BaseActivity
import com.devengo.presentation.views.base.BaseViewModel
import kotlinx.android.synthetic.main.$layout$_activity.*
import kotlinx.android.synthetic.main.toolbar_back.*
import org.koin.android.viewmodel.ext.android.viewModel

class $class$Activity : BaseActivity() {
    override val layoutId: Int = R.layout.$layout$_activity
    override val viewModel: $class$ViewModel by viewModel()

    companion object {
        fun open(activity: Activity) {
            val intent = Intent(activity, $class$Activity::class.java)
            activity.startActivity(intent)
        }
    }

    override fun setupObservers() {
        viewModel.state.observe(this, Observer { manageState(it) })
        viewModel.navigationState.observe(this, Observer { manageNavigation(it) })
    }

    override fun manageState(state: BaseViewModel.State) {
        when (state) {
            $class$ViewModel.State.Default -> {
                setupToolbar()
                setToolbarTitle()
            }
        }
    }

    private fun manageNavigation(state: $class$ViewModel.NavigationState) {
        when (state) {
            is $class$ViewModel.NavigationState.Close ->
                finish()
        }
    }

    private fun setupToolbar() {
        toolbar_back_image.setOnClickListener { viewModel.onBackPressed() }
    }

    private fun setToolbarTitle() {
        toolbar_title.text = getString(R.string.$layout$_title)
    }
}

```

### BaseViewModel

```
import androidx.lifecycle.LiveData
import androidx.lifecycle.MutableLiveData
import com.devengo.domain.errors.Failure
import com.devengo.domain.logger.BusinessLogger
import com.devengo.presentation.views.base.BaseViewModel

class $name$ViewModel(
        logger: BusinessLogger
) : BaseViewModel(logger) {
    sealed class State : BaseViewModel.State() {
        object Loading : State()
        object Default : State()
        data class Error(val failure: Failure) : State()
    }

    sealed class Navigation {
        object $destination$ : Navigation()
    }

    sealed class NavigationState {
        data class Navigate(val navigation: Navigation) : NavigationState()
        object Close : NavigationState()
    }

    val navigationState: LiveData<NavigationState>
    get() = viewNavigationState

    private val viewNavigationState = MutableLiveData<NavigationState>()

    override fun initialState() {
        viewState.value = State.Default
    }

    fun onBackPressed() {
        viewNavigationState.value = NavigationState.Close
    }
}

```

### BaseFragment

```
import androidx.lifecycle.Observer
import com.devengo.presentation.common.registerViewModelContract
import com.devengo.presentation.common.viewModelContract
import com.devengo.presentation.R
import com.devengo.presentation.views.base.BaseFragment
import com.devengo.presentation.views.base.BaseViewModel
import org.koin.android.viewmodel.ext.android.viewModel

class $class$Fragment : BaseFragment() {
    override val layoutId: Int = R.layout.$layout$_fragment
    override val viewModel: $class$ViewModel by viewModel()

    private val viewModelContract by viewModelContract<$class$Contract>()

    override fun setupObservers() {
        viewModel.state.observe(this, Observer { manageState(it) })
    }

    private fun manageState(state: BaseViewModel.State) {
        when (state) {
            $class$ViewModel.State.Default -> {
            }
        }
    }

    companion object {
        const val TAG = "$upperCaseClassName$_FRAGMENT"

        fun <T : $class$Contract> newInstance(contract: Class<T>): $class$Fragment {
            return $class$Fragment()
                .apply { arguments = registerViewModelContract(contract) }
        }
    }
}

```

### VM

```
viewModel {
    $class$ViewModel($args$)
}
```

### Guidelines

```
    <androidx.constraintlayout.widget.Guideline
        android:id="@+id/vertical_left_guideline"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintGuide_percent="@dimen/default_vertical_left_guideline" />

    <androidx.constraintlayout.widget.Guideline
        android:id="@+id/vertical_right_guideline"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintGuide_percent="@dimen/default_vertical_right_guideline" />

    <androidx.constraintlayout.widget.Guideline
        android:id="@+id/horizontal_top_guideline"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        app:layout_constraintGuide_percent="@dimen/default_horizontal_top_guideline" />

    <androidx.constraintlayout.widget.Guideline
        android:id="@+id/horizontal_bottom_guideline"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        app:layout_constraintGuide_percent="@dimen/default_horizontal_bottom_guideline" />
```

### Toolbar

### TextView, ImageView

### Parent constraints
