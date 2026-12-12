# Machine-Learning Models 𝌭

- ## Regression
    Regression models (both linear and non-linear) are used for predicting a real value, like salary for example or weather etc.

    - ### Simple Linear Regression
    - ### Multiple Linear Regression
    - ### Polynomial Regression
    - ### Support Vector for Regression (SVR)
    - ### Decision Tree Regression
    - ### Random Forest Regression
    ---
    ### Simple Linear Regression
    Equation for simple linear regression
    ```bash
        ŷ = b + mx

        ŷ = Dependent variable (output)
        b = y-intercept (constant)
        m = Slope coefficient
        x = Independent variable (Input or feature)
    ```
    ---
    ### Multiple Linear Regression
    MLR predict single continous outcome using two or more input variables at the same time.
    Each input get its own coefficient.

    Equation:
    ```bash
        ŷ = b0 + b1X1 + b2X2 + .... + bnXn

        ŷ: The dependent (outcome) variable, you wanted to predict.
        X1,X2,Xn: Independent variables
        b0: The y-intercept (constant)
        b1,b2,bn: slope coefficient
    ```
    The model tyically estimate these coefficient using Ordinary Least Squuared (OLS), which minimize the sum of squared differences between actual and predicated values.

    ### Polynomial Linear Regression
    PLR is a regression algorithm that models a curved (non-linear) relationship between an independent varibale (x) and dependent variable (y) by raising the original feature to higher powers (X2, X3,..., Xn)

    Equation:
    ```bash
        ŷ = b0 + b1.X1 + b2.X12 + b3.X13 + ... + bn.Xn

        ŷ: The dependent (outcome) variable, you wanted to predict.
        X: Independent variables
        b0: The y-intercept (constant)
        b1,b2,bn: slope coefficient
    ```
