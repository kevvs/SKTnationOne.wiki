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
