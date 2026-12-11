form = input("which form is it in?\n1:\ny=ax^2+bx+c\n2:\ny=(ax+b)(cx+d)\n3:\ny=a(x-h)^2 +k\n>>>")
form = form
form = int(form)
if form == 1:
    a = input("Enter A variable\nvalue: ")
    b = input("Enter B variable\nvalue: ")
    c = input("Enter C variable\nvalue: ")
    a = a
    b = b
    c = c
    a = float(a)
    b = float(b)
    c = float(c)
    if a == 0:
        print("ERROR: variable A\nmust have a\nnon-zero value!")
    else:
        ta = (a/a)
        tb = (b/a)
        tc = (c/a)
        ea = (((0 - 1) * b) + ((b**2) - (4 * a * c))**(1/2)) / (2 * a)
        eb = (((0 - 1) * b) - ((b**2) - (4 * a * c))**(1/2)) / (2 * a)
        x = (ea + eb) / 2
        y = ((a * (x**2)) + (b * x) + (c))
        x = str(x)
        y = str(y)
        xt = ((0 - 1) * b) / (2 * a)
        yt = ((a * (xt**2)) + (b * xt) + (c))
        xt = str(xt)
        yt = str(yt)
        print("(" + x + ", " + y + ")\nor\n(" + xt + ", " + yt + ")")
if form == 2:
    a = input("In the form of\ny=(ax+b)(cx+d),\nwhat is a?\n>> ")
    b = input("In the form of\ny=(ax+b)(cx+d),\nwhat is b?\n>> ")
    c = input("In the form of\ny=(ax+b)(cx+d),\nwhat is c?\n>> ")
    d = input("In the form of\ny=(ax+b)(cx+d),\nwhat is d?\n>> ")
    a = a
    b = b
    c = c
    d = d
    a = float(a)
    b = float(b)
    c = float(c)
    d = float(d)
    if a == 0 or c == 0:
        print("ERROR: variable a\nor variable c\nmust have a\nnon-zero value!")
    else:
        aa = (a * c)
        ba = ((a * d) + (b * c))
        ca = (b * d)
        xa = ((0 - 1) * ba) / (2 * aa)
        ya = ((aa * (xa**2)) + (ba * xa) + (ca))
        xa = str(xa)
        ya = str(ya)
        print("(" + xa + ", " + ya + ")")
if form == 3:
    h = input("In the form of\ny=a(x-h)^2 +k,\nwhat is h?\n>> ")
    k = input("In the form of\ny=a(x-h)^2 +k,\nwhat is k?\n>> ")
    print("(" + h + ", " + k + ")")
if form == 67:
  print("Welcome to math.\nLock in.")
if form != 1 and form != 2 and form != 3 and form != 67:
    print("Form error.\nTry again later.")
