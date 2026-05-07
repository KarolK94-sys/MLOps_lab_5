# Lab 5 – wersjonowanie danych i śledzenie eksperymentów

## Część 1 – DVC

Dane Ames Housing zostały dodane do DVC. W repo są tylko pliki .dvc, same dane siedzą w lokalnym remote. Skonfigurowałem remote, dodałem pliki i sprawdziłem że dvc checkout przywraca odpowiednią wersję danych po zmianie commita w gicie.

## Część 2 – MLflow

### Eksperyment 1 – scikit-learn z autologgingiem

Przetestowałem 5 modeli: Ridge, Decision Tree, KNN, Random Forest, Gradient Boosting. Autologging sam zapisał parametry i metryki.

Najlepiej wypadł Gradient Boosting (R² ≈ 0.90). Ridge poradził sobie lepiej niż KNN i Decision Tree co było trochę zaskakujące. Modele ensemble generalnie wypadają lepiej.

### Eksperyment 2 – PyTorch z manualnym logowaniem

Prosta sieć: 2 warstwy ukryte (128 neuronów), dropout 0.1, walidacja krzyżowa 5-krotna. Logowałem ręcznie RMSE, MAE, R² dla każdego folda.

Jeden fold wypadł znacznie gorzej niż pozostałe – bez CV tego bym nie zauważył. Do MLflow zapisałem też metadane z DVC żeby wiadomo było z jakiej wersji danych był eksperyment.

Autologging jest wygodniejszy ale przy PyTorch trzeba logować ręcznie bo nie ma dla niego wsparcia jak dla sklearn.
