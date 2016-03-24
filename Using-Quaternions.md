##Create a quaternion

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create a quaternion
    R4DEngine::R4DQuaternion q(90,axis);

##Addition

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create two quaternions
    R4DEngine::R4DQuaternion q(90,axis);
    R4DEngine::R4DQuaternion p(10,axis);
    
    //Add quaternions
    R4DEngine::R4DQuaternion nQ=q+p;
    
    //Add quaternions
    q+=p;

##Subtraction

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create two quaternions
    R4DEngine::R4DQuaternion q(90,axis);
    R4DEngine::R4DQuaternion p(10,axis);
    
    //Subtract quaternions
    R4DEngine::R4DQuaternion nQ=q-p;
    
    //Subtract quaternions
    q-=p;

##Quaternion multiplication

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create two quaternions
    R4DEngine::R4DQuaternion q(90,axis);
    R4DEngine::R4DQuaternion p(10,axis);
    
    //Quaternion multiplication
    R4DEngine::R4DQuaternion nQ=q*p;
    
    //Quaternion multiplication
    q-=p;
    
    //Quaternion multiplication
    R4DEngine::R4DQuaternion nP=q.multiply(p);

##Quaternion Scalar Multiplication

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create a quaternion
    R4DEngine::R4DQuaternion q(90,axis);
    
    //scalar multiplication
    R4DEngine::R4DQuaternion nQ=q*3;
    
    //scalar multiplication
    q*=3;

##Magnitude (Norm)

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create a quaternion
    R4DEngine::R4DQuaternion q(90,axis);
    
    //Magnitude (Norm)
    float magnitude=q.norm();

##Normalize (Unit-Norm)

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create a quaternion
    R4DEngine::R4DQuaternion q(90,axis);
    
    //Normalize
    q.normalize();

##Conjugate

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create a quaternion
    R4DEngine::R4DQuaternion q(90,axis);
    
    //Quaternion conjugate
    R4DEngine::R4DQuaternion conjugate=q.conjugate();

##Inverse

    //Create an axis vector
    R4DEngine::R4DVector3n axis(1,0,0);
    
    //create a quaternion
    R4DEngine::R4DQuaternion q(90,axis);
    
    //Quaternion inverse
    R4DEngine::R4DQuaternion conjugate=q.inverse();

##Vector Rotation using quaternion

    //Vector to rotate
    R4DEngine::R4DVector3n v(0,1,0);

    //axis of rotation: x-axis
    R4DEngine::R4DVector3n axis(1,0,0);

    //rotate vector v about axis by 90 degrees
    R4DEngine::R4DVector3n rotatedVector=v.rotateVectorAboutAngleAndAxis(90, axis);
