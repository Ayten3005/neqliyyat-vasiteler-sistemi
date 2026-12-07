public Vehicle(string brand, int speed)
{
    Brand = brand;
    Speed = speed;
}

public virtual void MakeSound()
{
    Console.WriteLine("Neqliyyat vasitəsi ses cixarir.");
}
