##Creating vectors

    //Create a Vector
    R4DEngine::R4DVector3n vector(2,3,1);

##Adding vectors

    //create two vectors
    R4DEngine::R4DVector3n vector1(2,3,1);
    R4DEngine::R4DVector3n vector2(1,2,0);

    //adding: vector3=vector1+vector2

    R4DEngine::R4DVector3n vector3=vector1+vector2;

    //adding: vector1+=vector2

    vector1+=vector2;

##Subtracting vectors

    //create two vectors
    R4DEngine::R4DVector3n vector1(2,3,1);
    R4DEngine::R4DVector3n vector2(1,2,0);

    //subtraction: vector3=vector1-vector2

    R4DEngine::R4DVector3n vector3=vector1-vector2;

    //subtraction: vector1-=vector2

    vector1-=vector2;

##Scalar multiplication

    //Create two vectors
    R4DEngine::R4DVector3n vector1(2,3,1);
    R4DEngine::R4DVector3n vector2(1,2,0);

    //multiplication: vector3=5.0*vector2

    R4DEngine::R4DVector3n vector3=vector2*5.0;

    //multiplication: vector1*=7.0

    vector1*=7.0;

    //division: vector4=5.0/vector2
    R4DEngine::R4DVector3n vector4=vector2/5.0;

    //division: vector2/=7.0
    vector2/=7.0;

##Dot Vector Product

    //Create two vectors
    R4DEngine::R4DVector3n vector1(2,3,1);
    R4DEngine::R4DVector3n vector2(1,2,0);

    //dot product
    float dotProduc1=vector1.dot(vector2);
    float dotProduct2=vector1*vector2;  

##Cross Vector Product

    //Create two vectors
    R4DEngine::R4DVector3n vector1(2,3,1);
    R4DEngine::R4DVector3n vector2(1,2,0);

    //cross product
    R4DEngine::R4DVector3n vector3=vector1.cross(vector2);

    R4DEngine::R4DVector3n vector4=vector1%vector2;

    vector1%=vector2;

##Vector Magnitude

    //Create a vector
    R4DEngine::R4DVector3n vector1(2,3,1);

    //magnitude
    float magnitude=vector1.magnitude();

##Unit Vector

    //Create a vector
    R4DEngine::R4DVector3n vector1(2,3,1);

    //normalize the vector
    vector1.normalize(); 

