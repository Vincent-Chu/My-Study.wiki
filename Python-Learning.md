<pre>
>>> a = np.arange(6)
>>> a
array([0, 1, 2, 3, 4, 5])
>>> a.shape
(6,)

>>> b = a.reshape(-1, 1)
>>> b
array([[0],
       [1],
       [2],
       [3],
       [4],
       [5]])
>>> b.shape
(6,1)


</pre>