# Pipeline
    from sklearn.preprocessing import StandardScaler
    from sklearn.decomposition import PCA
    from sklearn.linear_model import LogisticRegression

    from sklearn.pipeline import Pipeline

    pipe_lr = Pipeline([('sc', StandardScaler()),
                    ('pca', PCA(n_components=2)),
                    ('clf', LogisticRegression(random_state=1))
                    ])
    pipe_lr.fit(X_train, y_train)
    print('Test accuracy: %.3f' % pipe_lr.score(X_test, y_test))

# GridSearch
    from sklearn.model_selection import GridSearchCV
    param_grid = [
                  {'n_estimators': [3, 10, 30], 'max_features': [2, 4, 6, 8]},
                  {'bootstrap': [False], 'n_estimators': [3, 10], 'max_features': [2, 3, 4]},
                 ]
 
    forest_reg = RandomForestRegressor()
    grid_search = GridSearchCV(forest_reg, param_grid, cv=5,
                          scoring='neg_mean_squared_error')
 
    grid_search.fit(housing_prepared, housing_labels)
    grid_search.best_params_
    grid_search.best_estimator_

# RandomizedSearchCV
    import numpy as np
    import pandas as pd
    import xgboost as xgb
    from sklearn.grid_search import RandomizedSearchCV
  
  
    #导入训练数据
    traindata = pd.read_csv("/traindata.txt",sep = ',')
    traindata = traindata.set_index('instance_id')
    trainlabel = traindata['is_trade']
    del traindata['is_trade']
    print(traindata.shape,trainlabel.shape)
  
  
    #分类器使用 xgboost
    clf1 = xgb.XGBClassifier()
  
    #设定搜索的xgboost参数搜索范围，值搜索XGBoost的主要6个参数
    param_dist = {
        'n_estimators':range(80,200,4),
        'max_depth':range(2,15,1),
        'learning_rate':np.linspace(0.01,2,20),
        'subsample':np.linspace(0.7,0.9,20),
        'colsample_bytree':np.linspace(0.5,0.98,10),
        'min_child_weight':range(1,9,1)
        }
  
    #RandomizedSearchCV参数说明，clf1设置训练的学习器
    #param_dist字典类型，放入参数搜索范围
    #scoring = 'neg_log_loss'，精度评价方式设定为“neg_log_loss“
    #n_iter=300，训练300次，数值越大，获得的参数精度越大，但是搜索时间越长
    #n_jobs = -1，使用所有的CPU进行训练，默认为1，使用1个CPU
    grid = RandomizedSearchCV(clf1,param_dist,cv = 3,scoring = 'neg_log_loss',n_iter=300,n_jobs = -1)
  
    #在训练集上训练
    grid.fit(traindata.values,np.ravel(trainlabel.values))
    #返回最优的训练器
    best_estimator = grid.best_estimator_
    print(best_estimator)
    #输出最优训练器的精度
    print(grid.best_score_)

https://www.cnblogs.com/wj-1314/p/10422159.html