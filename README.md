# MUI-workshop01-addition-of-two-numbers
```
================================================================================
                        WORKSHOP 01 SUBMISSION
================================================================================
Student Name    : NADIN KRISHNASAMY B
Register Number : 212225240095
Department      : AIML
Institution     : Saveetha Engineering College
Slot / Activity : Slot 4V1-1 -- WORKSHOP 01 --- ADDITION OF TWO NUMBERS
Objective       : Getting two values and displaying the result (summation value)
                  in a text box using Android Studio, with a Copy button.
================================================================================
```
# LAYOUT FILE (activity_main.xml)
```
<androidx.coordinatorlayout.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="?attr/colorSurface"
    tools:context=".MainActivity">

    <androidx.core.widget.NestedScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:clipToPadding="false"
        android:fillViewport="true">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="20dp">

            <!-- Student & Workshop Header Card -->
            <com.google.android.material.card.MaterialCardView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="12dp"
                android:layout_marginBottom="20dp"
                app:cardBackgroundColor="?attr/colorSurfaceContainerLow"
                app:cardCornerRadius="16dp"
                app:cardElevation="0dp"
                app:strokeColor="?attr/colorOutlineVariant"
                app:strokeWidth="1dp">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical"
                    android:padding="16dp">

                    <TextView
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:text="@string/workshop_badge"
                        android:textAppearance="?attr/textAppearanceLabelMedium"
                        android:textColor="?attr/colorPrimary"
                        android:textStyle="bold" />

                    <TextView
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="4dp"
                        android:text="@string/student_name_display"
                        android:textAppearance="?attr/textAppearanceTitleMedium"
                        android:textColor="?attr/colorOnSurface"
                        android:textStyle="bold" />

                    <TextView
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="2dp"
                        android:text="@string/student_reg_dept_display"
                        android:textAppearance="?attr/textAppearanceBodyMedium"
                        android:textColor="?attr/colorOnSurfaceVariant" />

                </LinearLayout>

            </com.google.android.material.card.MaterialCardView>

            <!-- App Title & Subtitle -->
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_gravity="center_horizontal"
                android:layout_marginBottom="6dp"
                android:text="@string/title_summation_calculator"
                android:textAppearance="?attr/textAppearanceHeadlineMedium"
                android:textColor="?attr/colorOnSurface"
                android:textStyle="bold" />

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_gravity="center_horizontal"
                android:layout_marginBottom="24dp"
                android:text="@string/subtitle_enter_numbers"
                android:textAppearance="?attr/textAppearanceBodyMedium"
                android:textColor="?attr/colorOnSurfaceVariant" />

            <!-- Input Card -->
            <com.google.android.material.card.MaterialCardView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginBottom="20dp"
                app:cardCornerRadius="16dp"
                app:cardElevation="0dp"
                app:strokeColor="?attr/colorOutlineVariant"
                app:strokeWidth="1dp">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical"
                    android:padding="20dp">

                    <com.google.android.material.textfield.TextInputLayout
                        android:id="@+id/inputLayoutNum1"
                        style="@style/Widget.Material3.TextInputLayout.OutlinedBox"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:layout_marginBottom="16dp"
                        android:hint="@string/hint_first_number"
                        app:boxCornerRadiusBottomEnd="12dp"
                        app:boxCornerRadiusBottomStart="12dp"
                        app:boxCornerRadiusTopEnd="12dp"
                        app:boxCornerRadiusTopStart="12dp">

                        <com.google.android.material.textfield.TextInputEditText
                            android:id="@+id/etNum1"
                            android:layout_width="match_parent"
                            android:layout_height="wrap_content"
                            android:inputType="numberDecimal|numberSigned"
                            android:maxLines="1" />

                    </com.google.android.material.textfield.TextInputLayout>

                    <com.google.android.material.textfield.TextInputLayout
                        android:id="@+id/inputLayoutNum2"
                        style="@style/Widget.Material3.TextInputLayout.OutlinedBox"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:hint="@string/hint_second_number"
                        app:boxCornerRadiusBottomEnd="12dp"
                        app:boxCornerRadiusBottomStart="12dp"
                        app:boxCornerRadiusTopEnd="12dp"
                        app:boxCornerRadiusTopStart="12dp">

                        <com.google.android.material.textfield.TextInputEditText
                            android:id="@+id/etNum2"
                            android:layout_width="match_parent"
                            android:layout_height="wrap_content"
                            android:inputType="numberDecimal|numberSigned"
                            android:maxLines="1" />

                    </com.google.android.material.textfield.TextInputLayout>

                </LinearLayout>

            </com.google.android.material.card.MaterialCardView>

            <!-- Action Buttons -->
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginBottom="20dp"
                android:orientation="horizontal">

                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btnClear"
                    style="@style/Widget.Material3.Button.OutlinedButton"
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_marginEnd="8dp"
                    android:layout_weight="1"
                    android:paddingVertical="12dp"
                    android:text="@string/btn_clear"
                    app:cornerRadius="12dp" />

                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btnAdd"
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_marginStart="8dp"
                    android:layout_weight="1"
                    android:paddingVertical="12dp"
                    android:text="@string/btn_calculate_sum"
                    app:cornerRadius="12dp" />

            </LinearLayout>

            <!-- Result Card -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/cardResult"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:visibility="gone"
                app:cardBackgroundColor="?attr/colorSurfaceContainerHigh"
                app:cardCornerRadius="16dp"
                app:cardElevation="0dp"
                app:strokeColor="?attr/colorPrimary"
                app:strokeWidth="1dp"
                tools:visibility="visible">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical"
                    android:padding="20dp">

                    <LinearLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:gravity="center_vertical"
                        android:orientation="horizontal">

                        <TextView
                            android:layout_width="0dp"
                            android:layout_height="wrap_content"
                            android:layout_weight="1"
                            android:text="@string/result_label"
                            android:textAppearance="?attr/textAppearanceTitleMedium"
                            android:textColor="?attr/colorPrimary"
                            android:textStyle="bold" />

                        <com.google.android.material.button.MaterialButton
                            android:id="@+id/btnCopy"
                            style="@style/Widget.Material3.Button.TonalButton"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:contentDescription="@string/desc_copy_result"
                            android:text="@string/btn_copy"
                            app:cornerRadius="10dp" />

                    </LinearLayout>

                    <TextView
                        android:id="@+id/tvResult"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="8dp"
                        android:textAppearance="?attr/textAppearanceHeadlineLarge"
                        android:textColor="?attr/colorOnSurface"
                        android:textIsSelectable="true"
                        android:textStyle="bold"
                        tools:text="42.5" />

                </LinearLayout>

            </com.google.android.material.card.MaterialCardView>

        </LinearLayout>

    </androidx.core.widget.NestedScrollView>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```
# JAVA SOURCE FILE (MainActivity.java)
```

package com.example.workshopmuid;

import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.os.Bundle;
import android.view.View;
import android.view.inputmethod.InputMethodManager;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;

import com.google.android.material.button.MaterialButton;
import com.google.android.material.card.MaterialCardView;
import com.google.android.material.snackbar.Snackbar;
import com.google.android.material.textfield.TextInputEditText;
import com.google.android.material.textfield.TextInputLayout;

import java.text.DecimalFormat;

public class MainActivity extends AppCompatActivity {

    private static final String STUDENT_NAME = "Abinesh A";
    private static final String REGISTER_NUMBER = "212225240002";
    private static final String DEPARTMENT = "AIML";

    private TextInputLayout inputLayoutNum1, inputLayoutNum2;
    private TextInputEditText etNum1, etNum2;
    private MaterialButton btnAdd, btnClear, btnCopy;
    private MaterialCardView cardResult;
    private TextView tvResult;

    private String lastResultText = "";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        WindowCompat.enableEdgeToEdge(getWindow());
        setContentView(R.layout.activity_main);

        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        initViews();
        setupListeners();
    }

    private void initViews() {
        inputLayoutNum1 = findViewById(R.id.inputLayoutNum1);
        inputLayoutNum2 = findViewById(R.id.inputLayoutNum2);
        etNum1 = findViewById(R.id.etNum1);
        etNum2 = findViewById(R.id.etNum2);
        btnAdd = findViewById(R.id.btnAdd);
        btnClear = findViewById(R.id.btnClear);
        btnCopy = findViewById(R.id.btnCopy);
        cardResult = findViewById(R.id.cardResult);
        tvResult = findViewById(R.id.tvResult);
    }

    private void setupListeners() {
        btnAdd.setOnClickListener(v -> calculateSum());
        btnClear.setOnClickListener(v -> clearFields());
        btnCopy.setOnClickListener(v -> copyToClipboard());
    }

    private void calculateSum() {
        inputLayoutNum1.setError(null);
        inputLayoutNum2.setError(null);

        String s1 = etNum1.getText() != null ? etNum1.getText().toString().trim() : "";
        String s2 = etNum2.getText() != null ? etNum2.getText().toString().trim() : "";

        boolean hasError = false;

        if (s1.isEmpty()) {
            inputLayoutNum1.setError("Please enter the first number");
            hasError = true;
        }

        if (s2.isEmpty()) {
            inputLayoutNum2.setError("Please enter the second number");
            hasError = true;
        }

        if (hasError) {
            return;
        }

        try {
            double num1 = Double.parseDouble(s1);
            double num2 = Double.parseDouble(s2);
            double sum = num1 + num2;

            DecimalFormat df = new DecimalFormat("#.##########");
            lastResultText = df.format(sum);

            tvResult.setText(lastResultText);
            cardResult.setVisibility(View.VISIBLE);

            hideKeyboard();

            Snackbar.make(
                    findViewById(R.id.main),
                    "Sum calculated for " + STUDENT_NAME + " (" + REGISTER_NUMBER + ")",
                    Snackbar.LENGTH_SHORT
            ).show();

        } catch (NumberFormatException e) {
            Snackbar.make(findViewById(R.id.main), "Please enter valid numeric values", Snackbar.LENGTH_SHORT).show();
        }
    }

    private void clearFields() {
        etNum1.setText("");
        etNum2.setText("");
        inputLayoutNum1.setError(null);
        inputLayoutNum2.setError(null);
        cardResult.setVisibility(View.GONE);
        lastResultText = "";
        etNum1.requestFocus();
        hideKeyboard();
    }

    private void copyToClipboard() {
        if (lastResultText.isEmpty()) {
            return;
        }

        String clipPayload = lastResultText + " | " + STUDENT_NAME + " (" + REGISTER_NUMBER + ", " + DEPARTMENT + ")";
        ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
        ClipData clip = ClipData.newPlainText("Summation Result", clipPayload);
        if (clipboard != null) {
            clipboard.setPrimaryClip(clip);
            Snackbar.make(findViewById(R.id.main), "Result copied to clipboard", Snackbar.LENGTH_SHORT).show();
        }
    }

    private void hideKeyboard() {
        View view = getCurrentFocus();
        if (view != null) {
            InputMethodManager imm = (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
            if (imm != null) {
                imm.hideSoftInputFromWindow(view.getWindowToken(), 0);
            }
        }
    }
}
```

#  STRINGS RESOURCE FILE (strings.xml)
--------------------------------------------------------------------------------
```
<resources>
    <string name="app_name">Workshop 01 - Addition</string>
    <string name="workshop_badge">SLOT 4V1-1 • WORKSHOP 01</string>
    <string name="student_name_display">Name: NADIN KRISHNASAMY B</string>
    <string name="student_reg_dept_display">Reg No: 212225240095 • Dept: AIML</string>
    <string name="title_summation_calculator">Addition of Two Numbers</string>
    <string name="subtitle_enter_numbers">Enter two numeric values to compute their sum</string>
    <string name="hint_first_number">First Number</string>
    <string name="hint_second_number">Second Number</string>
    <string name="btn_clear">Clear</string>
    <string name="btn_calculate_sum">Add Numbers</string>
    <string name="result_label">Summation Value</string>
    <string name="btn_copy">Copy</string>
    <string name="desc_copy_result">Copy summation result to clipboard</string>
</resources>

```
# OUTPUT SCREENSHOT
<img width="1050" height="523" alt="screenshot" src="https://github.com/user-attachments/assets/fc14db8d-7bf1-4d97-b3f6-4877957f3619" />
