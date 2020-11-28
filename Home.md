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
        viewModel.navigationState.observe(this, Observer { manageNavigation(it) })
        confirm_button.onClick { viewModel.confirmButtonClicked() }
    }

    override fun manageState(state: BaseViewModel.State) {
    }

    private fun manageNavigation(state: $class$ViewModel.NavigationState) {
        when (state) {
            is $class$ViewModel.NavigationState.Close -> 
                finish()
        }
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

class $class$ViewModel(
    private val logger: BusinessLogger
) : BaseViewModel(logger) {

    sealed class NavigationState {
        object Close : NavigationState()
    }

    sealed class State : BaseViewModel.State() {
        object Default : State()
        object Loading : State()
        data class Error(val failure: Failure) : State()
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

### Guidelines

### Toolbar

### TextView, ImageView

### Parent constraints
