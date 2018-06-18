val data = Array(Array(1,2,3), Array(4,5,6,7,8))
val rdd = sc.parallelize(data, 2)

// Print the RDD of arrays.
rdd.collect().foreach(a => println(a.size))

// Use map() to create an RDD with the array sizes.
val countRDD = rdd.map(a => a.size)

// Print the elements of this new RDD.
countRDD.collect().foreach(a => println(a))

// Use filter() to create an RDD with just the longer arrays.
val bigRDD = rdd.filter(a => a.size > 3)

// Print each remaining array.
bigRDD.collect().foreach(a => {
    a.foreach(e => print(e + " "))
    println()
  })
