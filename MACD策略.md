简单移动双线有个缺点，就是最近几天所占的权重小，EMA和WMA弥补了这个缺陷，会把更多的权重放在最近的日期。

talib是一个第三方的库，可以提供很多指标供使用。其中MACD是指数移动平均聚散指标，
macd，macdsignal,macdhist=talib.macd(close, long, short, singal)

其中macd去除了EMA频繁发出假信号的缺陷，使结果更加平滑。
当macd大于0的时候表示买入信号，小于0的时候表示卖出信号。

macd = 12 天 EMA - 26 天 EMA
macdsignal = 9 天 MACD的EMA
macdhist = MACD - MACD signal