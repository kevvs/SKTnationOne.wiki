area.txt

	Координаты рассматриваемой сетки
	
  Полные координаты

	xmin - минимум по x
	xmax - максимум по x
	ymin - минимум по y
	ymax - максимум по y
	zmin - минимум по z
	zmax - максимум по z

	xnum - число ячеек по x
	ynum - число ячеек по y
	znum - число ячеек по z
        
   Закрашенные области

	incnum - количество областей
	includes[] - границы областей incnum * [xmin, xmax, ymin, ymax, zmin, zmax, xnum, ynum, znum]

receivers.txt
	
	В нашем случае от -2000 до 6000
	
	N - число приемников
	receivers[i].first.x - координата x 
	receivers[i].first.y - координата y 
	receivers[i].first.z - координата z 

config.txt

	use_alpha 		- использовать регуляризацию по альфа
	use_gamma 		- использовать регуляризацию по гамма
	alpha0 			- начальное значение alpha
	dalpha 			- шаг увеличения alpha
	alpha_coeff 	        - во сколько раз может возрасти значение функционала
	gamma0 			- начальное значение gamma
	dgamma 			- шаг увеличения gamma
	gamma_coeff 	        - на сколько порядков может возрасти значение функционала
	gamma_diff 		- разница между соседями, которую считаем уже разницей


Пример json файла

```javascript
json file

var data = {
	area : {
		xmin : 1,
		xmax : 2,
		ymin : 1,
		ymax : 2,
		zmin : 1,
		zmax : 2,
		xnum : 1,
		ynum : 2,
		znum : 3,		
		incnum : 4,
		includes : [
			{
				xmin : 1,
				xmax : 2,
				ymin : 1,
				ymax : 2,
				zmin : 1,
				zmax : 2,
				xnum : 1,
				ynum : 2,
				znum : 3
			}, {
				xmin : 1,
				xmax : 2,
				ymin : 1,
				ymax : 2,
				zmin : 1,
				zmax : 2,
				xnum : 1,
				ynum : 2,
				znum : 3
			}, {
				xmin : 1,
				xmax : 2,
				ymin : 1,
				ymax : 2,
				zmin : 1,
				zmax : 2,
				xnum : 1,
				ynum : 2,
				znum : 3
			}, {
				xmin : 1,
				xmax : 2,
				ymin : 1,
				ymax : 2,
				zmin : 1,
				zmax : 2,
				xnum : 1,
				ynum : 2,
				znum : 3
			}
		]
	},
	receivers : {
		N : 1600,
		receivers.first : [
			{
				x : 1,
				y : 1,
				z : 1
			}, {
				x : 1,
				y : 1,
				z : 1
			}, {
				x : 1,
				y : 1,
				z : 1
			}, {
				x : 1,
				y : 1,
				z : 1
			},...
		]
	},
	config : {
		use_alpha : 0,
		use_gamma : 1,
		alpha0 : 1,
		dalpha : 1,
		alpha_coeff : 1,
		gamma0 : 1,
		dgamma : 1,
		gamma_coeff : 1,
		gamma_diff : 1
	}
}
```